The Random Response mechanism is a simple differential privacy algorithm. It works like this:

1. Flip a coin (it doesn't literally flip a coin, but it's easier to explain this way) If it's heads, return the truth and stop. But if it's tails, continue with the algorithm.
2. Flip the coin again. If it's heads, return ``true``. If it's tails, return ``false``.

To use this method, use the ``random()`` function.

    random(response_list)

``response_list`` is the list of responses.