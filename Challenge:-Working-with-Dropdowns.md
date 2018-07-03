## Goals
1. Get familiar with **Selenium** and **C#**
2. Know what a dropdown element looks like in HTML
3. Learn about the `SelectElement` class from `OpenQA.Selenium.Support.UI`

## The Challenge
1. Go to https://statsroyale.com
2. Go to `Popular Decks`
3. Sort by `Tournaments`
4. Sort by `Win Percentage`
5. Assert that win percentage is `91.05%`
    - At the time of this writing, the highest win percentage was 91.05%
    - Change the assertion criteria as needed

## The Completed Challenge
Try to get as far as you can without looking at the `CompletedChallenge.cs` file. The given answer is just _one_ of the many ways the challenge can be completed.

Here's a few things you'll notice:
1. I use a different `By` mechanism for almost every element
    - This is just so you can see how elements can be found using different mechanisms
    - Use the **easiest** mechanism for the element you are finding. That's the best practice.
    - `id` and `name` are easiest, but `css` and `xpath` are the most powerful
2. If you're on Mac or Linux, the Chrome window does not maximize
    - The `--start-maximized` argument only works on Windows. This is a known issue on Mac and Linux
    - There is a way to workaround, but it's not covered in this challenge. Check out my YouTube vids!
3. Some elements I hold in a variable and some I don't
    - This is just for readability. There is no need for me to hold the elements in `step 2`
    - Although `steps 3-5` could be one-liners, it would harder to read 