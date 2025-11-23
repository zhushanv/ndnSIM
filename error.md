### 编译器版本呢不匹配
- error: ‘optional’ in namespace ‘std’ does not name a template type-----std::optional<ns3::EventId> m_timerEvent;
- 指定CXXFLAGS="-std=c++17" ./waf configure

### (ns-core)modules找不到（还是版本不匹配的问题）
- 建立软链接
cd /usr/local/lib/pkgconfig
sudo ln -s libns3.35-core-optimized.pc libns3-dev-core-debug.pc
sudo ln -s libns3.35-network-optimized.pc libns3-dev-network-debug.pc
sudo ln -s libns3.35-internet-optimized.pc libns3-dev-internet-debug.pc
sudo ln -s libns3.35-point-to-point-optimized.pc libns3-dev-point-to-point-debug.pc
sudo ln -s libns3.35-mobility-optimized.pc libns3-dev-mobility-debug.pc
sudo ln -s libns3.35-applications-optimized.pc libns3-dev-applications-debug.pc
sudo ln -s libns3.35-ndnSIM-optimized.pc libns3-dev-ndnSIM-debug.pc
- 设定环境变量
PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:$PKG_CONFIG_PATH ./waf configure --debug
### debug mode无输出
./waf configure --disable-python --enable-examples
### 最终能够运行的命令
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig:$PKG_CONFIG_PATH (export之后就)
CXXFLAGS="-std=c++17" ./waf configure --debug
虽然有警告：
Selected debug mode, but CXXFLAGS is set to a custom value "-std=c++14 -std=c++17"
Default flags "-O0 -Og -g3 -pedantic -Wall -Wextra -Wnon-virtual-dtor -Wno-error=deprecated-declarations -Wno-error=maybe-uninitialized -Wno-unused-parameter -fdiagnostics-color" will not be used

### 真的调不好版本了，放弃单独在文件夹里放scenario的方式