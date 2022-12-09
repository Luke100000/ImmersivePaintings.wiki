Thumbnails are the previews in the selector.
Immersive Paintings has 4 level of details, each with half the resolution than the level before. Specify the minimum resolution to avoid small-image spam.
```java
public int thumbnailSize = 128;
public int lodResolutionMinimum = 32;
```

The thresholds at which level of details become active. Higher values are mostly useless, smaller values will delay loading. Values are normalized to pixel density, so the half LoD becomes active when there are more than 2 painting pixels per screen pixels.
```java
public float halfResolutionThreshold = 2.0f;
public float quarterResolutionThreshold = 4.0f;
public float eighthResolutionThreshold = 8.0f;
```

The packsetSize (in bytes) are the smallest unit of data transferred. Can't be higher than approximately a megabyte.
Packets per seconds limit the packets sent or uploaded. Multiply both values to get the bandwidth limitation.
```java
public int maxPacketsPerSecond = 20;
public int packetSize = 64 * 1024;
```

Minecraft tends to check whether an image has space every 5 seconds. Quite a waste, so Immersive Paintings disables this by default.
```java
public boolean testIfSpaceEmpty = false;
```

Control the amount and size of user uploads.
```java
public int maxUserImageWidth = 4096;
public int maxUserImageHeight = 4096;
public int maxUserImages = 1000;
```

Toggles the players tab and allow player to share their paintings.
```java
public boolean showOtherPlayersPaintings = true;
```