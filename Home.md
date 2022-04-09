Welcome to the GY-521_MPU6050 wiki! The following is everything I have created for this project.

A header and a c file were created to assist in the use of the MPU6050 using only C code. The MPU6050 uses an I2C communication protocol, so cI2C, a project by SMFSW on GitHub was included (link in README). The files I created, however, allows you to bypass any knowledge about cI2C, or any information about the register mapping of the MPU6050.

The three methods created by me will make it easier to initialize the chip, as well as much easier to read the important information off of the chip. The mpu_read_data method will load all of the information out of the registers of the MPU6050 that corresponds to the data it collects. This means you only need to call one method, and you have access to any information you might want.

Using my library will save a significant amount of time if you are trying to use the MPU6050 in only c. Although it is really well written, the cI2C libraries still need to be understood, as well as many aspects about the chip before you can properly communicate with the MPU6050.