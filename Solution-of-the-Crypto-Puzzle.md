# Solution of the Crypto Puzzle

## The Puzzle

-----BEGIN STAKENET SIGNED MESSAGE-----
```
A puzzle for geeks.
I would like to play a game.
100 XSN are hidden in this image.
Will you be talented enough to find them?
https://xsnexplorer.io/addresses/XhrmssQUS54HTXw7smPduMS2sdpaMDSGyv
```
-----BEGIN SIGNATURE-----
```
XhrmssQUS54HTXw7smPduMS2sdpaMDSGyv
```
```
HHalubApYzVB9hsGLuxGCeM3KRNW6wyGx93/w4rldxRuZkEmd9lQ57qHX0XID5kbspvLz16qXtI8e0vwNCNPSpY=
```
-----END STAKENET SIGNED MESSAGE-----


![stakenet.png](https://raw.githubusercontent.com/hermesesus/Puzzles/master/_resources/d87da10ef19549ad9eef1fe4592e4251.png)

* * *

## The Hint

![Hint](https://raw.githubusercontent.com/hermesesus/Puzzles/master/_resources/4de6e7ba02ed45bcbf08aea781017828.png)

* * *

## The Solution

- The theme of my puzzle was [steganography](https://en.wikipedia.org/wiki/Steganography).

### First Hidden Message

- Using a raster graphics editor, you could "play" with brightness and contrast until you reveal the first hidden message:
```
FGNXRARGFPBYQFGNXVATFBYHGVBA
```
![first_message.jpg](https://raw.githubusercontent.com/hermesesus/Puzzles/master/_resources/5cd6f5d2df364908995e9a7a395de452.jpg)

- After applying [ROT13](https://en.wikipedia.org/wiki/ROT13), you get:
```
STAKENETSCOLDSTAKINGSOLUTION
```
which can be written:
```
Stakenet's cold staking solution
```
- The answer is of course: **TPoS**

### Second Hidden Message

- If you take a closer look at the top left corner, you'll notice seven coloured squares.

![second_message.jpg](https://raw.githubusercontent.com/hermesesus/Puzzles/master/_resources/3c3ef86a231449e5869113d3d71edff0.jpg)

- Using a raster graphics editor, you could determine the hexadecimal colour code ([HTML notation](https://en.wikipedia.org/wiki/Web_colors)) of each square:
```
412074 68756e 646572 696e67 206f70 686964 69616e
```
which can be written:
```
41 20 74 68 75 6e 64 65 72 69 6e 67 20 6f 70 68 69 64 69 61 6e
```
- After converting the HEX code into printable characters using [ASCII](https://en.wikipedia.org/wiki/ASCII) character encoding, you get:
```
A thundering ophidian
```
- Thundering = Lightning
- Ophidian = Snake
- It's obviously a reference to Stakenet's Lightning Router: **Viper**

### Third Hidden Message

- This one is more difficult to find.
- I used the [Least Significant Bit](https://en.wikipedia.org/wiki/Bit_numbering#Least_significant_bit) (LSB) steganography technique to store information in the least significant bits of the image.
- Using the appropriate tool, you could find a [Base64](https://en.wikipedia.org/wiki/Base64) string:
```
VGhlIGV4YWN0IG1vbWVudCB0aGUgam91cm5leSBiZWdhbg==
```
- After decoding, you get:
```
The exact moment the journey began
```
- It's a reference to the Timestamp of [Stakenet's Genesis Block](https://xsnexplorer.io/blocks/0) (block 0): **1520274471**

### The Hidden File

- Maybe the most difficult part of the puzzle.
- When looking at the [Hex Dump](https://en.wikipedia.org/wiki/Hex_dump) of the PNG file, you could see that an **Ogg Vorbis audio file** is hidden after the end of the PNG file.
```
001871e0: 1205 de67 a7a5 8eaa 5d55 83d9 294c 86cb  ...g....]U..)L..
001871f0: 25fc 84fe fafa faff 01b0 bf09 7b09 4cee  %...........{.L.
00187200: 9b00 0000 0d74 4558 7443 6f6d 6d65 6e74  .....tEXtComment
00187210: 0062 6970 3338 3b89 d6e5 0000 0000 4945  .bip38;.......IE
00187220: 4e44 ae42 6082 4f67 6753 0002 0000 0000  ND.B`.OggS......
00187230: 0000 0000 dbf0 c00a 0000 0000 fe31 7baa  .............1{.
00187240: 011e 0176 6f72 6269 7300 0000 0002 44ac  ...vorbis.....D.
00187250: 0000 ffff ffff 00f4 0100 ffff ffff b801  ................
00187260: 4f67 6753 0000 0000 0000 0000 0000 dbf0  OggS............
00187270: c00a 0100 0000 0f1d 151a 1261 ffff ffff  ...........a....
00187280: ffff ffff ffff ffff ffff ffff 3c03 766f  ............<.vo
00187290: 7262 6973 3500 0000 5869 7068 2e4f 7267  rbis5...Xiph.Org
001872a0: 206c 6962 566f 7262 6973 2049 2032 3031   libVorbis I 201
001872b0: 3830 3331 3620 284e 6f77 2031 3030 2520  80316 (Now 100% 
001872c0: 6665 7765 7220 7368 656c 6c73 2901 0000  fewer shells)...
001872d0: 0018 0000 0045 4e43 4f44 4552 3d56 4c43  .....ENCODER=VLC
001872e0: 206d 6564 6961 2070 6c61 7965 7201 0576   media player..v
001872f0: 6f72 6269 7329 4243 5601 0008 0000 8022  orbis)BCV......"
00187300: 4c18 c480 d090 5500 0010 0000 a0ac 3796  L.....U.......7.
```
- Take note of this other clue: `bip38`. It will be very important later.
- Using the appropriate tool (for instance  [xxd](https://www.systutorials.com/docs/linux/man/1-xxd/)), you could extract that audio file.

[audio.ogg](https://raw.githubusercontent.com/hermesesus/Puzzles/master/_resources/2ec3fb4883d54c87a5d90e674eb6b38e.ogg)

- **The spectrogram of the audio file reveals a surprise**

![Spectrogram](https://raw.githubusercontent.com/hermesesus/Puzzles/master/_resources/6edcf55582184fa19ad029327911eaca.png)

**A QR code!**

- The QR code, once scanned, gives you this data:
```
6PRNfzMz1wnrdCoNajDdGS414e2nxhK1oNCETv1ZGTjkvzAfQ919sqf9G5
```

### BIP 38

- A little research about [BIP38](https://bitcoinpaperwallet.com/bip38-password-encrypted-wallets/) would have led you to the following conclusion: `6PRNfzMz1wnrdCoNajDdGS414e2nxhK1oNCETv1ZGTjkvzAfQ919sqf9G5` is a BIP38 encrypted private key!
- Another little research in my [Git](https://github.com/hermesesus/WalletGenerator.net) would have led you to an (unofficial) Stakenet paper wallet!
- Using the three words found earlier (`TPoS`, `Viper` & `1520274471`) as passphrase `TPoSViper1520274471`, you could decrypt the BIP38 encrypted privkey.

![Paper Wallet](https://raw.githubusercontent.com/hermesesus/Puzzles/master/_resources/7a9c4d999ebd447f843077acc2457b42.png)

- All you had to do is import the Private Key WIF on your XSN Core wallet to claim the prize!

### Congratulations to arpox for being the fastest to solve this puzzle!!!