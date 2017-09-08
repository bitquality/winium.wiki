### **Welcome to the winium wiki! Below code demonstrates how to use winium for windows/desktop app automation using selenium.**

package com.bitquality.core.automation;
        
        import org.openqa.selenium.winium.DesktopOptions;
        import org.openqa.selenium.winium.WiniumDriver;
        import org.openqa.selenium.winium.WiniumDriverService;
        
        import java.io.File;
        
        /*
           Ref: https://github.com/2gis/Winium/tree/master/java
           https://github.com/2gis/Winium.Desktop
           https://github.com/2gis/Winium.Desktop/releases
        
         */
        public class SeleniumDriverFactory {
            WiniumDriver winiumDriver;
            WiniumDriverService winiumDriverService;
            DesktopOptions desktopOptions;
            String driverPath="C:/Users/gopim/Downloads/Winium.Desktop.Driver/Winium.Desktop.Driver.exe";
        
            SeleniumDriverFactory()
            {
                desktopOptions = new DesktopOptions();
                //desktopOptions.setApplicationPath("C:/windows/system32/calc.exe");
                desktopOptions.setApplicationPath("C:\\Windows\\System32\\notepad.exe");
        
                winiumDriverService = new WiniumDriverService.Builder()
                        .usingDriverExecutable(new File(driverPath))
                        .usingPort(9999)
                        .withVerbose(true)
                        .withSilent(false)
                        .buildDesktopService();
        
                winiumDriver = new WiniumDriver(winiumDriverService,desktopOptions);
        
            }
        
            public static void main(String[] args) {
                SeleniumDriverFactory webDriverFactory = new SeleniumDriverFactory();
                System.out.println(webDriverFactory!=null);
            }
        }
        
        
