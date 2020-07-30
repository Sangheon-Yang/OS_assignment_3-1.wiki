Expanding the maximum size of a file
=========================

Original Design in xv6
-------------------

- [param.h]

```c
#define FSSIZE 1000 
```

- [fs.h]

```c
#define BSIZE 512  // block size
...
#define NDIRECT 12
#define NINDIRECT (BSIZE / sizeof(uint))
....
// On-disk inode structure
struct dinode {
  short type;           // File type
  short major;          // Major device number (T_DEV only)
  short minor;          // Minor device number (T_DEV only)
  short nlink;          // Number of links to inode in file system
  uint size;            // Size of file (bytes)
  uint addrs[NDIRECT+1];   // Data block addresses
};
```

- [file.h]

```c
// in-memory copy of an inode
struct inode {
  uint dev;           // Device number
  uint inum;          // Inode number
  int ref;            // Reference count
  struct sleeplock lock; // protects everything below here
  int valid;          // inode has been read from disk?
  short type;         // copy of disk inode
  short major;
  short minor;
  short nlink;
  uint size;
  uint addrs[NDIRECT+1];
};
```

xv6는 12개의 direct block 과 1개의 indirect block 으로 inode가 구성되어있고, 

이로써 파일이 사용할수 있는 block의 최대 갯수는 12+(512/4) = 140 이고,

사용할수 잇는 블럭을 최대한 사용했을때 파일하나의 최대 크기는 (512*12)+(1*512*(512/4))= 71680byte 이다.

FSSIZE 변수는 1000으로 되어있지만 이상태로서는 1000개중 140의 블럭만 사용할 수 있다.

아래 그림에서와 같이 점선 윗부분에 있는 내용만 구현이 되어있는 상태이다.


![image](/uploads/ad468487bdada29aaddcbf8763bcd5d6/image.png)

Design & Edition for Expanding the Maximum Size of a File
-----------------------

위 그림처럼 10개의 Direct, 1개의 Single Indirect, 1개의  Double Indirect, 1개의 Triple Indirect 를 구현하기 위해 위에서 언급했던 구조체와 상수값들을 수정해주었다.

- **[param.h]**

**FSSIZE**를 1000 에서 40000으로 늘려줌으로서 최대 40000블럭 (40000*512 = 20480000byte) 크기의 파일을 관리할 수 있다.
```c
#define FSSIZE 40000
```

- **[fs.h]**

addr[13]에서 10개의 index는 DIRECT, 1개는 SINGLE INDIRECT, 1개는 DOUBLE INDIRECT, 1개는 TRIPLE INDIRECT 이다.

사용할수 있는 블럭을 최대한 사용 했을때 파일의 최대 크기는 (10 + 128 + 128*128 + 128*128*128)블럭으로서,

2113674*512 = 1,082,201,088 byte 이다. (하지만 FSSIZE 가 40000 이므로 실제 최대 크기는 약 20MB이다.)

```c
#define NDIRECT 10
#define NINDIRECT (BSIZE / sizeof(uint))
#define NINDIRECTDOUBLE ((BSIZE / sizeof(uint))*(BSIZE / sizeof(uint)))
#define NINDIRECTTRIPLE ((BSIZE / sizeof(uint))*(BSIZE / sizeof(uint))*(BSIZE / sizeof(uint)))
#define MAXFILE (NDIRECT + NINDIRECT + NINDIRECTDOUBLE + NINDIRECTTRIPLE)
// On-disk inode structure
struct dinode {
  short type;           // File type
  short major;          // Major device number (T_DEV only)
  short minor;          // Minor device number (T_DEV only)
  short nlink;          // Number of links to inode in file system
  uint size;            // Size of file (bytes)
  uint addrs[NDIRECT+3];   // Data block addresses
};
```

- **[file.h]**

inode 구조체도 dinode 구조체와 마찬가지로 addr[10+3] 으로 수정해주었다.
```c
// in-memory copy of an inode
struct inode {
  uint dev;           // Device number
  uint inum;          // Inode number
  int ref;            // Reference count
  struct sleeplock lock; // protects everything below here
  int valid;          // inode has been read from disk?
  short type;         // copy of disk inode
  short major;
  short minor;
  short nlink;
  uint size;
  uint addrs[NDIRECT+3];//NDIRECT=10; single, double, triple; all 13.
};
```

- **[fs.c]**

**bmap()**함수역시 indirect 의 layer가 많아짐으로 인해 추가적인 Edition이 필요했다.

Original xv6 의 bmap에서는 direct block 12개와 single indirect 1개(128blocks)만 매핑하도록 구현되어있기 때문에 

block number(bn)를 128*128(DOUBLE INDIRECT), 128*128*128(TRIPLE INDIRECT) 범위일때도 비교를 추가로 해주도록 구현했다.

[Details]:

> - single indirect까지는 original xv6 implementation을 그대로 사용하였다.

> - double indirect (bn < NINDIRECTDOUBLE(128*128)) 에서는

> addr[NDIRECT+1] -> a[bn/NINDIRECT(128)] -> a[bn % NINDIRECT(128)]

> (TOP node) -> (first layer node index) -> (Second layer node index)

> 위 순서대로 탐색(mapping)을 진행하도록 했다.

> - triple indirect (bn < NINDIRECTTRIPLE(128*128*128)) 에서는

> addr[NDIRECT+2] -> a[bn / NINDIRECTDOUBLE] -> a[(bn % NINDIRECTDOUBLE) / NINDIRECT] -> a[bn % NINDIRECT]

> (TOP node) -> (first layer node index) -> (second layer node index) -> (third layer node index)

> 위 순서대로 탐색(mapping)을 진행하도록 했다.

> - Double layer 과  Triple layer 을 구현하면서 각각 layer 에서 block index의 값을 설정하는것이 매우 힘든 작업이었던것 같다.

```c
// Return the disk block address of the nth block in inode ip.
// If there is no such block, bmap allocates one.
static uint
bmap(struct inode *ip, uint bn)
{
  uint addr, *a;
  struct buf *bp;
  ////P4 edited//////////////////////////////////
  
  //direct 일때
  if(bn < NDIRECT){
    if((addr = ip->addrs[bn]) == 0)
      ip->addrs[bn] = addr = balloc(ip->dev);
    return addr;
  }
  bn -= NDIRECT;
  
  //single layer indirect 일때
  if(bn < NINDIRECT){
    // Load indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT]) == 0)
      ip->addrs[NDIRECT] = addr = balloc(ip->dev);
    
	//(1) first layer index [bn]
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn]) == 0){
      a[bn] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    return addr;
  }
  //double layer indirect 일때
  if(bn < NINDIRECTDOUBLE){
    // Load indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT+1]) == 0)
      ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);
	//(1) first layer index [bn / NINDIRECT]
	bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn / NINDIRECT]) == 0){
      a[bn / NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    
	//(2) second layer index [bn % NINDIRECT]
	bp = bread(ip->dev, addr);
	a = (uint*)bp->data;
	if((addr = a[bn % NINDIRECT]) == 0){
	  a[bn % NINDIRECT] = addr = balloc(ip->dev);
	  log_write(bp);
	}
	brelse(bp);
    return addr;
  }
  //triple layer indirect 일때
  if(bn < NINDIRECTTRIPLE){
    // Load indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT+2]) == 0)
      ip->addrs[NDIRECT+2] = addr = balloc(ip->dev);
	//(1) first layer index [bn / NINDIRECTDOUBLE]
	bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn / NINDIRECTDOUBLE]) == 0){
      a[bn / NINDIRECTDOUBLE] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    
	//(2) second layer index [(bn % NINDIRECTDOUBLE) / NINDIRECT]
	bp = bread(ip->dev, addr);
	a = (uint*)bp->data;
	if((addr = a[(bn % NINDIRECTDOUBLE) / NINDIRECT]) == 0){
	  a[(bn % NINDIRECTDOUBLE) / NINDIRECT] = addr = balloc(ip->dev);
	  log_write(bp);
	}
	brelse(bp);
    
	//(3) Third layer index [bn % NINDIRECT]
	bp = bread(ip->dev, addr);
	a = (uint*)bp->data;
	if((addr = a[bn % NINDIRECT]) == 0){
	  a[bn % NINDIRECT] = addr = balloc(ip->dev);
	  log_write(bp);
	}
	brelse(bp);
    return addr;
  }
  panic("bmap: out of range");
}
```

**itrunc()**함수역시 indirect 의 layer가 많아짐으로 인해 추가적인 Edition이 필요했다.

Original xv6 의 itrunc()에서는 direct block 12개와 single indirect 1개(128blocks)까지만 탐색하여 datablock들을 free 해주기 때문에 

DOUBLE INDIRECT, TRIPLE INDIRECT 에 속해있는 datablcok들도 추가로 탐색하여 free 해줄수 있도록 추가하여 구현했다.

[Details]:

> - TRIPLE INDIRECT 까지 탐색을 하기위해 가각 1개씩 이었던 buf 와 uint[] 를 2개씩 더 선언해주었다.

> - single indirect까지는 original xv6 implementation을 그대로 사용하였다.

> - DOUBLE INDIRECT 는 single indirect 와 유사한 구조를 가지고, 다른점은 내부에서 for문을 한번 더 사용하여 한단계 아래에 있는 layer 까지 free를 해주는 부분이 있는 점이다.

> - TRIPLE INDIRECT 역시 구조는 single indirect와 유사하고, single indirect보다 두개의 layer가 더 있기 때문에 for문을 두번 사용하여 두단계 아래에 있는 layer 까지 free를 해주는 부분이 다른 점이다.

> itrunc() 함수는 단순히 indirect level에 따라 for문을 여러번 사용하여 맨 아래 layer에 있는 datablock을 모두 free해주는 형태이기 때문에 생각보다 어렵지 않게 구현할수 있었다.

```c
static void
itrunc(struct inode *ip)
{
  int i, j, k;
  struct buf *bp;
  struct buf *bp1;
  struct buf *bp2;
  uint *a;
  uint *b;
  uint *c;
  for(i = 0; i < NDIRECT; i++){
    if(ip->addrs[i]){
      bfree(ip->dev, ip->addrs[i]);
      ip->addrs[i] = 0;
    }
  }
  //Single layer block
  if(ip->addrs[NDIRECT]){
    bp = bread(ip->dev, ip->addrs[NDIRECT]);
    a = (uint*)bp->data;
    for(i = 0; i < NINDIRECT; i++){
      if(a[i])
        bfree(ip->dev, a[i]);
    }
	brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT]);
    ip->addrs[NDIRECT] = 0;
  }
  //double layer block
  if(ip->addrs[NDIRECT+1]){
    bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
    a = (uint*)bp->data;
	for(i = 0; i < NINDIRECT; i++){//first layer
      if(a[i]){
		bp1 = bread(ip->dev, a[i]);
		b = (uint*)bp1->data;
		for(j = 0; j < NINDIRECT; j++){//second layer
          if(b[j])
			bfree(ip->dev, b[j]);
		}
		brelse(bp1);
        bfree(ip->dev, a[i]);
	  }
    }
	brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT+1]);
    ip->addrs[NDIRECT+1] = 0; 
  }
  //triple layer block
  if(ip->addrs[NDIRECT+2]){
    bp = bread(ip->dev, ip->addrs[NDIRECT+2]);
    a = (uint*)bp->data;
	for(i = 0; i < NINDIRECT; i++){//first layer
      if(a[i]){
		bp1 = bread(ip->dev, a[i]);
		b = (uint*)bp1->data;
		for(j = 0; j < NINDIRECT; j++){//second layer
          if(b[j]){
			bp2 = bread(ip->dev, b[j]);
			c = (uint*)bp2->data;
            for(k = 0; k < NINDIRECT; k++){//third layer
			  if(c[k]){
			    bfree(ip->dev, c[k]);
			  }
			}
            brelse(bp2);
			bfree(ip->dev, b[j]);
		  }
		}
		brelse(bp1);
        bfree(ip->dev, a[i]);
	  }
    }
	brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT+2]);
    ip->addrs[NDIRECT+2] = 0;
  }
  ip->size = 0;
  iupdate(ip);
}
```

Result of testing 'test_hugefile.c'
----------------------------------
- create test

- read test

- stress test

위 3개의 test 모두 시간이 매우 오래걸리는 편이지만 무리없이 잘 실행되고 에러가 발생하지 않는다.

test_hugefile 프로그램이 종료되고, xv6 sh 에서 'ls'로 파일 목록을 확인해보면  약 16MB크기의 'hugefile'이 잘 생성되어있었다.
