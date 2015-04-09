Welcome to the Simila wiki!

Simila is a library to help you find string similarities.

It's as simple as following:

```c#
var simila = new Simila();

// Comparing Words
Assert.IsTrue(simila.IsSimilar("Lamborghini", "Lanborgini"));


// Comparing Expressions
Assert.IsTrue(simila.IsSimilar("Lamborghini is some great car", "Lanborgini is some graet kar"));
```

You can check similarities with desired `Treshold`:

```c#
// Accepts as similar if their at least 50% similar.
var similaEasy = new Simila(){Treshold=0.5};
// considered as similar.
Assert.IsTrue(similaEasy.IsSimilar("Lamborghini", "Lanborgni"));

// Accepts as similar if their at least 80% similar.
var similaHard = new Simila(){Treshold=0.8};
// considered as NOT similar!
Assert.IsFalse(similaEasy.IsSimilar("Lamborghini", "Lanborgni"));
```

You know that `Car` is more similar to `Kar` than to `Nar`, because `C` and `K` are more mistakable than `C` and `N`.
Also `Color` is more similar to `Colour` than "Kolor".

Simila lets you to train her. You can train Simila as easy as:

```c#

// If mistake cost of "C" to "X" is 1 (very unsimilar!)
// and mistake cost of "C" to "C" is 0 (very similar, same!), than
// the mistake cost of "C" to "K" is 0.6 (some sort of similar)
simila.AddCommonMistake("C", "K", mistakeCost: 0.6);

// Training simila, so she knows that "Color" and "Colour" are very similar.
simila.AddCommonMistake("Color", "Colour", mistakeCost: 0.1);
```


We studied lots of similarity scenarios in business applications and tried to design Simila as a good answer for these business scenarios.

