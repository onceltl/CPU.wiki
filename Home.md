Welcome to the CPU wiki!

# CPU元件信号

## VGA顶层模块

简介：通过clk信号不断的扫描输出屏幕。写入的字符即为在屏幕上按顺序显示。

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
