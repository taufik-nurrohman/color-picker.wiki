Plugin
------

~~~ .javascript
$.fn.CP = function() {
    var target = this,
        instances = [];
    function exit_but_this() {
        for (var i = 0, len = instances.length; i < len; ++i) {
            instances[i].exit();
        }
        this.enter();
    }
    for (var i = 0, len = target.length; i < len; ++i) {
        instances[i] = new CP(target[i]);
        instances[i].on("change", function(color) {
            this.target.value = '#' + color;
        });
        instances[i].on("click", exit_but_this);
    }
    return this;
};
~~~

Usage
-----

~~~ .javascript
$('input[type="color"]').CP();
~~~

Demo
----

https://jsfiddle.net/tovic/7frzcm1x

---

With Options
------------

~~~ .javascript
$.fn.CP = function(config) {
    config = $.extend({
        listen: "change",
        output: "hex" // `hex`, `rgb` or `hsv`
    }, config);
    var target = this,
        instances = [];
    function exit_but_this() {
        for (var i = 0, len = instances.length; i < len; ++i) {
            instances[i].exit();
        }
        this.enter();
    }
    for (var i = 0, len = target.length; i < len; ++i) {
        instances[i] = new CP(target[i]);
        instances[i].on(config.listen, function(color) {
            var v = '#' + color;
            if (config.output === 'rgb') {
                v = 'rgb(' + this.HEX2RGB(color).join(', ') + ')';
            } else if (config.output === 'hsv') {
                var hsv = this.HEX2HSV(color);
                v = 'hsv(' + hsv[0] + ', ' + hsv[1] + '%, ' + hsv[2] + '%)';
            }
            this.target.value = v;
        });
        instances[i].on("click", exit_but_this);
    }
    return this;
};
~~~

Usage
-----

~~~ .javascript
$('input[type="color"]').CP({output: "rgb"});
~~~