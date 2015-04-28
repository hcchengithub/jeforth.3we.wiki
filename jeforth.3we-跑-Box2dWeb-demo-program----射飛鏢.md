> Written with [StackEdit](https://stackedit.io/).

jeforth.3we 跑 Box2dWeb demo program
----------

請 click [demo 程式網址](http://figtaiwan.org/project/jeforth/jeforth.3we-master/index.html?include%20box2dweb-arrow.f)，把它跑起來。然後在畫面上任意 click 看「飛矢」飆射。我在 CSDN 找到 demo 程式，什麼都沒改，幾乎直接就在 jeforth.3htm 上跑了起來。感謝 金老師 指點，玩 HTML5 模擬真實世界可利用現成的「物理引擎」，眼睛一亮。我發現 Box2D.js 已經很久沒有維護了，隨後找到另有一版 Box2dWeb 更好用，且 CSDN 上有 RaymondCode 先生寫好的 demo。原始 HTML 檔很短很好懂:

    <html>
    <head>
        <title>Box2DWeb Test</title>
        <script type="text/javascript" src="js/Box2dWeb-2.1.a.3.min.js"></script>
        <script type="text/javascript" src="js/game.js"></script>
    </head>

    <body onload="init();">
        <canvas id="canvas" width="640" height="480" style="background-color:#333333;"></canvas>
    </body>
    </html>
 只做三件事，1）include BoxdWeb.js 進來，2）include 作者的 game.js demo 程式進來，3）在 web page 上準備好 canvas. 這三件事 jeforth.3we 都可以做。所以一試就成功了，改寫如下：
 
    <o> 
    <canvas id="canvas" width="640" height="480" style="background-color:#333333;"></canvas>
    </o> 
    constant canvas // ( -- obj ) canvas for Box2dWeb
    
    <h> 
    <script type="text/javascript" src="js/box2dweb/Box2dWeb-2.1.a.3.min.js"></script>
    </h> 
    constant Box2dWeb // ( -- obj ) The Box2dWeb.js script element
    
    <h> 
    <script type="text/javascript" src="playground/game.js"></script>
    </h> 
    constant game.js // ( -- obj ) The game.js script element
    
    js: init()


因為我把整包東西都放好了，故執行 jeforth.3we 的 HTA 版、HTML 版、Node-webkit 版 copy-paste 上面這段 code 就可以執行「射飛鏢」。也可以不必灌任何東西就在 Windows 下直接執行： 

    jeforth.hta include box2dweb-arrow.f

亦可。

* 本文在 Camdemy.com 上有 [Video 講解](http://www.camdemy.com/media/19317)
* [ZIP download the jeforth source code](http://github.com/hcchengithub/jeforth.3we) Box2dWeb and the arrow demo already in the package.
* CSDN raymondcode 大作：[[HTML5]使用Box2dWeb模拟飞行箭矢]( http://blog.csdn.net/raymondcode/article/details/8684222)

***

###jeforth.3we basic usages videos.
| No.   | Topic |No.|Topic|
--------|----------|----|----
| 1  | [Opening](http://www.camdemy.com/media/19253)                                  | 11 | [Tab auto-complete](http://www.camdemy.com/media/19263)|
| 2  | [Run the HTML version online](http://www.camdemy.com/media/19254)              | 12 | [Enter jump into the input box](http://www.camdemy.com/media/19264)|
| 3  | [Run the HTML version on local computer](http://www.camdemy.com/media/19255)   | 13 | [Up/Down recall command history](http://www.camdemy.com/media/19265)|
| 4  | [Run the HTA version](http://www.camdemy.com/media/19256)                      | 14 | [Alt-Up Reuse used commands](http://www.camdemy.com/media/19266)|
| 5  | [Run Node.js and Node-Webkit version](http://www.camdemy.com/media/19257)      | 15 | [Crtl- / Ctrl+ Zoom in/ Zoom out](http://www.camdemy.com/media/19267)|
| 6  | [F2 inputbox edit mode](http://www.camdemy.com/media/19258)                    | 16 | [Ctrl-Break stop all tasks](http://www.camdemy.com/media/19268)|
| 7  | [F4 Copy marked string to inputbox](http://www.camdemy.com/media/19259)        | 17 | [BackSpace trims the output box](http://www.camdemy.com/media/19269)|
| 8  | [F5 Restart](http://www.camdemy.com/media/19260)                               | 18 | [Help is helpful](http://www.camdemy.com/media/19270)|
| 9  | [Bigger/Smaller input box](http://www.camdemy.com/media/19261)                 | 19 | [jsc JavaScript Console](http://www.camdemy.com/media/19271)|
| 10 | [Esc clear input box](http://www.camdemy.com/media/19262)
