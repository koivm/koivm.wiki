I worked out Factorial and Fibonacci in `Scheme`. I think these are examples we can target for now. That's all without any error handling.

Also, `Haskell` has this neat trick that I'd like to see in a Lisp at some point: binary functions that have alphanumeric names are by default prefix, and those that have symbol names are by default infix. A function `foo x y` (where `x` and `y` are its arguments) can be called with either `foo x y` or ``x `foo` y`` (backticks to use it as infix). In contrast, a function `> x y` can be called with either `(>) x y` or `x > y`.

```scheme
;; Recursive
(define (factorial n)
  (if (<= n 0)
      1
      (* n (factorial (- n 1)))))

;; Tail recursive
(define (factorial-tail n x)
  (if (<= n 0)
      x
      (factorial-tail (- n 1) (* x n))))

(print (factorial 100))
(print (factorial-tail 100 1))

;; Recursive
(define (fibonacci n)
  (if (< n 2)
      n
      (+ (fibonacci (- n 1))
         (fibonacci (- n 2)))))

;; Tail recursive
(define (fibonacci-tail n a b)
  (if (= n 0)
      a
      (fibonacci-tail (- n 1) (+ b a) a)))

(print (fibonacci 40))
(print (fibonacci-tail 40 0 1))
```