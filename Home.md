Welcome to the CPU wiki!

# CPU元件信号

## VGA顶层模块

简介：通过clk信号不断的扫描输出屏幕。写入的字符即为在屏幕上按顺序显示。其中把一些不可见字符改为了特定操作(00001000表示backspace.)

component vga_test is

  PORT(

    clk         :  IN STD_LOGIC;  --50M，VGA扫描时钟

    clk_write   : IN   STD_LOGIC; -- 写入时钟

    rst         :  IN   STD_LOGIC;  --为低电平时重置

    write_enable   : IN STD_LOGIC;  --写入使能，为高电平时候能写入。

    write_char  : IN STD_LOGIC_VECTOR(15 downto 0); --写入的字符

    h_sync      :  OUT  STD_LOGIC;  --horiztonal sync pulse --行同步信号，和VGA外设通信用

    v_sync      :  OUT  STD_LOGIC;  --vertical sync pulse --场同步信号，和VGA外设通信用

    red, green, blue     : out STD_LOGIC_VECTOR(2 downto 0) --颜色输出，和VGA外设通信用

   ); 

end component;

## Instruction Memory控制单元

简介：控制ram2(指令存储器)的读写操作，采用组合逻辑实现内存的读写。

COMPONENT IMController

	PORT(

	        read_write_addr : IN std_logic_vector(15 downto 0);  --input信号，用于读入待写入地址

		write_data : IN std_logic_vector(15 downto 0);  --input信号，读入待写入数据

		mem_signal : IN std_logic;    --input信号，读写控制信号

		ram2_data : INOUT std_logic_vector(15 downto 0);  --用于与ram2通信  
    
		read_result : OUT std_logic_vector(15 downto 0);  --output信号，用于输出访存结果

		ram2_oe : OUT std_logic;  --用于与ram2通信

		ram2_we : OUT std_logic;  --用于与ram2通信

		ram2_en : OUT std_logic;  --用于与ram2通信

		ram2_addr : OUT std_logic_vector(17 downto 0) --用于与ram2通信

		);

END COMPONENT;