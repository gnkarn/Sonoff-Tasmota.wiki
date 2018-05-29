the code for this project is here  [bluesy multi IR](https://github.com/gnkarn/Multi-IrControl) 

i used irreceive_dumpv2.ino the is part of the irremotesp8266 lib to decode , and then the  python analisis tool .
this is the input to the tool

 ./auto_analyse_raw_data.py --code "uint16_t rawData[227] = {3730, 1496,  602, 1084,  594, 1082,  598, 418,  554, 444,  578, 428,  572, 1104,  550, 470,  554, 446,  576, 1102,  578, 1102,  580, 420,  550, 1128,  552, 454,  570, 444,  554, 1126,  578, 1100,  606, 418,  550, 1128,  578, 1102,  580, 424,  546, 472,  578, 1100,  580, 416,  580, 426,  542, 1130,  550, 458,  594, 418,  578, 420,  550, 458,  594, 418,  578, 420,  574, 446,  580, 416,  578, 424,  600, 420,  580, 416,  552, 452,  600, 416,  580, 416,  576, 432,  568, 444,  580, 416,  550, 1130,  578, 424,  600, 418,  580, 1084,  596, 416,  580, 426,  624, 1080,  572, 1104,  576, 444,  580, 416,  606, 394,  602, 418,  580, 418,  550, 456,  596, 416,  582, 416,  550, 454,  600, 416,  582, 416,  550, 454,  598, 418,  580, 420,  548, 456,  598, 416,  606, 392,  576, 1104,  550, 454,  624, 1050,  602, 418,  582, 418,  578, 422,  602, 418,  606, 390,  528, 474,  626, 392,  580, 416,  550, 454,  600, 416,  582, 416,  550, 454,  624, 392,  582, 416,  576, 430,  598, 416,  606, 390,  578, 446,  606, 390,  606, 392,  602, 404,  620, 390,  608, 392,  604, 418,  606, 390,  582, 424,  598, 416,  606, 390,  526, 476,  628, 390,  606, 390,  548, 454,  626, 390,  606, 392,  574, 430,  624, 390,  606, 1074,  606, 390,  526, 476,  628, 1052,  600, 1076,  604, 418,  634};  // UNKNOWN 59C99A23"


and this is the output:
Found 227 timing entries.
Potential Mark Candidates:
[3730, 634]}))
Potential Space Candidates:
[1496, 1130, 476]

Guessing encoding type:
Looks like it uses space encoding. Yay!

Guessing key value:
HDR_MARK   = 3730
HDR_SPACE  = 1496
BIT_MARK   = 634
ONE_SPACE  = 1130
ZERO_SPACE = 476

Decoding protocol based on analysis so far:

HDR_MARK+HDR_SPACE+1100010011010011011001001000000000000000001001001100000000000000000101000000000000000000000000000000000000100110
  Bits: 112
  Hex:  0xC4D364800024C000140000000026 (MSB first)
        0x640000000028000324000126CB23 (LSB first)
  Dec:  3992100527850402141372004924653606 (MSB first)
        2028240960365904913041680878717731 (LSB first)
  Bin:  0b1100010011010011011001001000000000000000001001001100000000000000000101000000000000000000000000000000000000100110 (MSB first)
        0b0110010000000000000000000000000000000000001010000000000000000011001001000000000000000001001001101100101100100011 (LSB first)
Total Nr. of suspected bits: 112

Generating a VERY rough code outline:

// WARNING: This probably isn't directly usable. It's a guide only.
#define HDR_MARK 3730U
#define BIT_MARK 634U
#define HDR_SPACE 1496U
#define ONE_SPACE 1130U
#define ZERO_SPACE 476U
#define XYZ_BITS 112U
#define XYZ_STATE_LENGTH 14U
// DANGER: More than 64 bits detected. A uint64_t for 'data' won't work!
// Function should be safe up to 64 bits.
void IRsend::sendXYZ(const uint64_t data, const uint16_t nbits, const uint16_t repeat) {
  enableIROut(38);  // A guess. Most common frequency.
  for (uint16_t r = 0; r <= repeat; r++) {
    // Header
    mark(HDR_MARK);
    space(HDR_SPACE);
    // Data
    // e.g. data = 0xC4D364800024C000140000000026, nbits = 112
    sendData(BIT_MARK, ONE_SPACE, BIT_MARK, ZERO_SPACE, data, nbits, true);
    // Footer
    mark(BIT_MARK);
    space(100000);  // A 100% made up guess of the gap between messages.
  }
}


// Alternative >64 bit Function
void IRsend::sendXYZ(uint8_t data[], uint16_t nbytes, uint16_t repeat) {
  // nbytes should typically be XYZ_STATE_LENGTH
  // data should typically be:
  //   uint8_t data[XYZ_STATE_LENGTH] = {0xC4, 0xD3, 0x64, 0x80, 0x00, 0x24, 0xC0, 0x00, 0x14, 0x00, 0x00, 0x00, 0x00, 0x26};
  // data[] is assumed to be in MSB order for this code.
  for (uint16_t r = 0; r <= repeat; r++) {
    sendGeneric(HDR_MARK, HDR_SPACE,
                BIT_MARK, ONE_SPACE,
                BIT_MARK, ZERO_SPACE,
                BIT_MARK
                100000, // 100% made-up guess at the message gap.
                data, nbytes,
                38000, // Complete guess of the modulation frequency.
                true, 0, 50);
}

### mark and space timing
![Mark and space](https://github.com/gnkarn/Sonoff-Tasmota/blob/master/pictures/Screen%20Shot%202018-05-29%20at%2020.44.04.png)

### meassure carrier frequency
![carrier f](https://github.com/gnkarn/Sonoff-Tasmota/blob/master/pictures/Screen%20Shot%202018-05-29%20at%2020.44.21.png)