# Here are some examples of code for quick start

## Initialisation and LED blinking
Classic "Hello World!" for embedded.
Configuring System Clocks.
Creating instanse of Delayer for precise time measurement.
Configuring General Input Output port for LED handling.
... and just blinking )

    #include <SysClock.h>
    #include <delay.h>
    #include <led.h>

    int main(void) {

        SetSysClockTo72();
        LED led(GPIOC, GPIO_Pin_13);
        Delay delayer;

        led.on();

        while (1) {

            delayer.ms(100);
            led.invert();
        }
    }

## USART with DMA, Output stream and Real Time Clock
Here we configure USART1 using Direct Memory Access controller instance previously created for required device.
DMA will let really quick data output, because processor will not wait in loop for data transmission end. Procedure just needs to configure DMA and USART, and than data is transmitted using hardware.
Than configure OStream instance to use our serial port for output.
This allows usage of easy text output in C++ style.
And at last configuring Real Time Clock and bring time to serial port.

    #include <SysClock.h>
    #include <delay.h>

    #include <dma.h>
    #include <usart.h>
    #include <rtc.h>
    #include <oStream.h>

    int main(void) {

        SetSysClockTo72();
        Delay delayer;

        DMA dmaForUsart(DMA::Device::USART1_TX);
        Usart usart1(1, dmaForUsart, 115200);
        OStream cout(usart1);

        cout << "\nSTM32F103C8T6. USART1 is ready.\nFirmware: ";
        cout << __DATE__ << ' ' << __TIME__;

        RealTimeClock rtc(delayer);
        DateTime dt;
        rtc.getTime(dt);

        cout << OStream::OutSet::dec;
        cout << "\nRTC: " << dt.date << "." << dt.month << "." << dt.year;
        cout << " " << dt.hours << ":" << dt.minutes << "." << dt.seconds;
    }