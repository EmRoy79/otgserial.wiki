Welcome to the otgserial wiki!
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>OTGSerial Library Documentation</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
        }
        .container {
            width: 80%;
            margin: 0 auto;
            padding: 20px;
        }
        h1, h2, h3 {
            color: #333;
        }
        code {
            background-color: #f4f4f4;
            padding: 2px 4px;
            border-radius: 4px;
        }
        pre {
            background-color: #f4f4f4;
            padding: 10px;
            border-radius: 4px;
            overflow-x: auto;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>OTGSerial Library Documentation</h1>
        <p>The OTGSerial library is designed to provide serial communication over USB OTG for ESP32 devices with OTG ports. This library allows you to send and receive data through the USB OTG port, enabling communication with a variety of USB devices.</p>

        <p><strong>Key Information:</strong></p>
        <ul>
            <li>Tested on ESP32S3 with onboard OTG port.</li>
            <li>Written for Arduino without the need for IDF component installation.</li>
            <li>User should not use <code>OTGSerialClass</code> directly. Use the <code>OTGSerial</code> object instead.</li>
            <li>Only CH340 devices are supported.</li>
            <li>Only one OTG connection is possible (static object).</li>
        </ul>

        <h2>Class: OTGSerialClass</h2>

        <h3>begin</h3>
        <p>Initializes the OTG serial communication with the specified baud rate.</p>
        <code>static void begin(unsigned long baudrate);</code>

        <h3>connected</h3>
        <p>Returns whether a device is currently connected.</p>
        <code>static bool connected();</code>

        <h3>unsupported</h3>
        <p>Returns whether the connected device is unsupported.</p>
        <code>static bool unsupported();</code>

        <h3>println</h3>
        <p>Sends a string with a newline character over OTG serial.</p>
        <code>static void println(char* data);</code>

        <h3>print</h3>
        <p>Sends data over OTG serial. Can send a single character, a string, or an integer.</p>
        <code>static void print(char data);<br>
        static void print(const char* data);<br>
        static void print(int data);</code>

        <h3>printf</h3>
        <p>Sends formatted data over OTG serial.</p>
        <code>static void printf(const char* format, ...);</code>

        <h3>clearBuffer</h3>
        <p>Clears the OTG serial buffer.</p>
        <code>static void clearBuffer();</code>

        <h3>available</h3>
        <p>Returns the number of bytes available to read. Can also check for a specific delimiter.</p>
        <code>static uint16_t available();<br>
        static uint16_t available(const char delimiter);</code>

        <h3>read</h3>
        <p>Reads a single byte from the OTG serial buffer.</p>
        <code>static int read();</code>

        <h3>readUntil</h3>
        <p>Reads data from the OTG serial buffer until the specified delimiter is found.</p>
        <code>static char* readUntil(const char delimiter);</code>

        <h2>Struct: Ringbuffer</h2>

        <h3>Constructor</h3>
        <p>Initializes the ring buffer with the specified size.</p>
        <code>Ringbuffer(uint16_t size);</code>

        <h3>Destructor</h3>
        <p>Destroys the ring buffer and frees allocated memory.</p>
        <code>~Ringbuffer();</code>

        <h3>push</h3>
        <p>Adds a single character or a block of data to the ring buffer.</p>
        <code>void push(char value);<br>
        void push(const char* data, uint16_t len);</code>

        <h3>pop</h3>
        <p>Removes and returns a single character from the ring buffer. Can also remove and return data up to a delimiter or a specific length.</p>
        <code>char pop();<br>
        char* pop(const char delimiter);<br>
        void pop(char* dest, uint16_t len);</code>

        <h3>available</h3>
        <p>Returns the number of bytes available in the ring buffer. Can also check for a specific delimiter.</p>
        <code>uint16_t available() const;<br>
        uint16_t available(const char delimiter);</code>

        <h3>clear</h3>
        <p>Clears the ring buffer.</p>
        <code>void clear();</code>

        <h2>Precompiler Definitions</h2>
        <ul>
            <li><strong>OTG_BUFFER_SIZE</strong><br>
                Description: Defines the size of the OTG inbound buffer.<br>
                Default: 128 bytes</li>
            <li><strong>OTG_OUT_BUFFER_SIZE</strong><br>
                Description: Defines the size of the OTG outbound buffer.<br>
                Default: 128 bytes</li>
            <li><strong>OTG_SERIAL_SETTINGS</strong><br>
                Description: Defines the serial settings for OTG communication.<br>
                Default: CS8 | NONE | STOP1</li>
            <li><strong>OTG_DAEMON_TASK_CORE</strong><br>
                Description: Defines the core for the OTG daemon task.<br>
                Default: Core 0</li>
            <li><strong>OTG_DAEMON_TASK_PRIORITY</strong><br>
                Description: Defines the priority for the OTG daemon task.<br>
                Default: Priority level 2</li>
            <li><strong>OTG_CLASS_TASK_CORE</strong><br>
                Description: Defines the core for the OTG class task.<br>
                Default: Core 1</li>
            <li><strong>OTG_CLASS_TASK_PRIORITY</strong><br>
                Description: Defines the priority for the OTG class task.<br>
                Default: Priority level 3</li>
            <li><strong>OTG_CLIENT_NUM_EVENT_MSG</strong><br>
                Description: Defines the number of event messages for the OTG client.<br>
                Default: 5</li>
            <li><strong>OTG_HW_CONTROL</strong><br>
                Description: Optional hardware control definition.<br>
                Default: Not defined</li>
        </ul>

        <h2>Examples</h2>

        <h3>Basic Usage Example</h3>
        <pre><code>
#include <OTGSerial.h>

#define TIMEOUT 100

char inputBuffer[256];
unsigned long lastReceiveTime = 0;
int bufferIndex = 0;

void setup() {
    Serial.begin(115200);
    OTGSerial.begin(9600);
}

void loop() {
    while (Serial.available() > 0) {
        char c = Serial.read();
        if (bufferIndex < sizeof(inputBuffer) - 1) {
            inputBuffer[bufferIndex++] = c;
        }
        lastReceiveTime = millis();
    }

    if (millis() - lastReceiveTime > TIMEOUT && bufferIndex > 0) {
        inputBuffer[bufferIndex] = '\0';
        OTGSerial.print(inputBuffer);
        bufferIndex = 0;
    }

    uint16_t available = OTGSerial.available('\n');
    if (available > 0) {
        char* line = OTGSerial.readUntil('\n');
        Serial.printf("(R) %d %s", available, line);
        free(line);
    }
    Serial.println(esp_get_free_heap_size());

    delay(10);
}
        </code></pre>
    </div>
</body>
</html>