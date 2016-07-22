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
        instances[i].on("drag", function(color) {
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