[mdl_GPSreceiveBin3](https://github.com/ivsg-psu/Hardware_RealTimeHardware_Audesse/blob/main/GPS_MPU_Interface/mdl_GPSreceiveBin3.slx) model receives GPS-bin3 message via RS232. Serial Read block parameters Board, Port, Baudrate, Data length, Data type, and Sample time must be updated based on the GPS configuration and MPU. This model is tested on Raspberry Pi4 and Hemisphere A325.

***

**gps_bin3_receive** is MATLAB S-Function (C-Code) to receive and convert binary data into human-readable form.

Define constants and initialize variables.
```
/* Includes_BEGIN */
#define INPUT_0_WIDTH 128
#define OUTPUT_0_WIDTH 24

static unsigned char msgBuff[INPUT_0_WIDTH];     // Global Variables to buffer serial port data
/* Includes_END */
```

Define functions that are called from the output wrapper.
```
/* Externs_BEGIN */
// function for converting all of the data to doubles
double parseCharToDouble(unsigned char *startByte)
{
    return (double)*startByte;
}

// function for converting all of the data to doubles
double parseShortToDouble(unsigned char *startByte)
{
    unsigned short *output = (unsigned short *)startByte;
    return (double)*output;
}

// function for converting all of the data to doubles
double parseLongToDouble(unsigned char *startByte)
{
    unsigned long long *output = (unsigned long long*)startByte;
    return (double)*output;
}

// function for converting all of the data to doubles
double parseFloatToDouble(unsigned char *startByte)
{
    float *output = (float*)startByte;
    return (double)*output;
}

// function for converting all of the data to doubles
double parseDoubleToDouble(unsigned char *startByte)
{
    double *output = (double*)startByte;
    return (double)*output;
}
/* Externs_END */
```

Start wrapper. Called once at the beginning of the simulation.
```
void gps_bin3_receive_Start_wrapper(void)
{
/* Start_BEGIN */
/*
 * Custom Start code goes here.
 */
/* Start_END */
}
```

Output wrapper. Called once every simulation step. **u0** and **u1** are pointers to the data received from GPS.
```
void gps_bin3_receive_Outputs_wrapper(const uint8_T *u0,
                                      const real_T *u1,
                                      real_T *y0,
                                      real_T *y1)
{
```

**Step 1:** Data from GPS is converted to 'unsigned char'.
```
/* Output_BEGIN */
for (int input_index = 0; input_index < INPUT_0_WIDTH; input_index++) {
    msgBuff[input_index] = (unsigned char) u0[input_index];
}
```

**Step 2:** Data from GPS is converted to the expected format. The specifications of bin3 message can be found [here](https://www.hemispheregnss.com/technical-resource-manual/Import_Folder/Bin3_Message.htm).
```
if (0 == u1[0]) {
    // Write to the output
    y0[0] = parseDoubleToDouble(msgBuff+8);    // GPS time of week
    y0[1] = parseShortToDouble(msgBuff+16);    // GPS week number
    y0[2] = parseShortToDouble(msgBuff+20);    // SATS used
    y0[3] = parseCharToDouble(msgBuff+22);    // NAV mode
    y0[4] = parseDoubleToDouble(msgBuff+24);    // Latitude
    y0[5] = parseDoubleToDouble(msgBuff+32);    // Longitude
    y0[6] = parseFloatToDouble(msgBuff+40);    // Altitude
    y0[7] = parseFloatToDouble(msgBuff+44);    // Horizontal speed
    y0[8] = parseFloatToDouble(msgBuff+48);    // Vertical velocity
    y0[9] = parseFloatToDouble(msgBuff+52);    // Course over ground
    y0[10] = parseFloatToDouble(msgBuff+56);    // Heading
    y0[11] = parseFloatToDouble(msgBuff+60);    // Pitch (roll for P1)
    y0[12] = parseShortToDouble(msgBuff+68);    // Age of differential
    y0[13] = parseShortToDouble(msgBuff+70);    // Attitude status
    y0[14] = parseFloatToDouble(msgBuff+72);    // Yaw stddev
    y0[15] = parseFloatToDouble(msgBuff+76);    // Pitch (roll) stddev
    y0[16] = parseFloatToDouble(msgBuff+80);    // Horizontal RMS
    y0[17] = parseFloatToDouble(msgBuff+84);    // Vertical RMS
    y0[18] = parseFloatToDouble(msgBuff+100);    // Covariance North-North
    y0[19] = parseFloatToDouble(msgBuff+104);    // Covariance North-East
    y0[20] = parseFloatToDouble(msgBuff+108);    // Covariance North-Up
    y0[21] = parseFloatToDouble(msgBuff+112);    // Covariance East-East
    y0[22] = parseFloatToDouble(msgBuff+116);    // Covariance East-Up
    y0[23] = parseFloatToDouble(msgBuff+120);    // Covariance Up-Up
} else {
    for (int output_index = 0; output_index < OUTPUT_0_WIDTH; output_index++) {
        y0[output_index] = 0; // Zero the output if there is no valid data
    }
}
```

**Step 3:** Write the status of GPS to the output.
```
y1[0] = u1[0];     // Status of input is same as status of output
/* Output_END */
}
```

Terminate wrapper. Called once at the end of the simulation.
```
void gps_bin3_receive_Terminate_wrapper(void)
{
/* Terminate_BEGIN */
/*
 * Custom Terminate code goes here.
 */
/* Terminate_END */
}
```