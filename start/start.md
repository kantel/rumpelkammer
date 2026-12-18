# Start

![](assets/tolaria.jpg)


Jetzt geht's lohos.


Schauen wir mal, was Tolaria alles kann[^1]. Das ist ein interner Wikilink: [[markor/firststeps]].

[^1]: Das ist eine Fußnote.

Wie sieht es aus mit Formeln? $e=mc^2$, auch abgesetzt:

$$
f(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2}
$$

Und Quelltext?

~~~python
  def __rsub__(other, self):
    x = other.x - self.x
    y = other.y - self.y
    result = PVector2(x, y)
    return result
~~~



