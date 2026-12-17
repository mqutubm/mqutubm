<img src="./horizon.svg" width="100%" alt="Qutubuddin • Computer Science, AI and Machine Learning" />

<p align="center">
  <a href="https://www.linkedin.com/in/mohammed-qutubuddin-mohtashim"><img src="./linkedin.svg" height="32" alt="LinkedIn" /></a>
  <a href="mailto:mqutubm97@gmail.com"><img src="./email.svg" height="32" alt="Email" /></a>
  <a href="https://github.com/mqutubm?tab=repositories"><img src="./repositories.svg" height="32" alt="Repositories" /></a>
</p>

I'm **Mohammed Qutubuddin Mohtashim**, a Computer Science and Engineering student specializing in AI and Machine Learning at Methodist College of Engineering & Technology, Hyderabad.

I like building tools that let you check the answer for yourself. If an invoice looks unusual, which amount is off? If a program takes quadratic time, which loops account for that growth?

## Selected projects

<a href="https://github.com/mqutubm/Reconcile"><img src="./reconcile.svg" width="100%" alt="Reconcile / Anomaly detection • Compare 508 and 515 against an order of 500" /></a>

[**Reconcile**](https://github.com/mqutubm/Reconcile) matches purchase orders, invoices and payments. In this academic prototype, I combined matching rules with an Isolation Forest model. Reviewers can compare the underlying records, record a decision and export the results.

`Python` `scikit-learn` `FastAPI` `SQLite` `React`

<details>
<summary><strong>Try a test case</strong> · For a ₹500 order, where does the amount check draw the line between ₹508 and ₹515?</summary>

**₹510.00 is the upper limit.** The allowed difference is the larger of ₹10 and 1% of the order. For ₹500, that gives us ₹10. ₹508 is only ₹8 over the order amount, while ₹515 is ₹15 over.

The code stores amounts in whole paise. That makes the boundary easy to test. ₹510.00 passes and ₹510.01 falls outside the limit. This check is separate from the model's anomaly score.

[Read the rule](https://github.com/mqutubm/Reconcile/blob/main/backend/app/core/money.py) · [See the test cases](https://github.com/mqutubm/Reconcile/blob/main/tests/test_reconcile.py)

</details>

[Matching logic](https://github.com/mqutubm/Reconcile/blob/main/backend/app/core/matcher.py) · [Model features](https://github.com/mqutubm/Reconcile/blob/main/backend/app/core/ml_engine.py)

<a href="https://github.com/mqutubm/Complexity-Analyzer"><img src="./alienx.svg" width="100%" alt="AlienX / Algorithm analysis • A square grid illustrates quadratic growth" /></a>

[**AlienX**](https://github.com/mqutubm/Complexity-Analyzer) breaks down loops and recursion to estimate time and space complexity. It reads Python's abstract syntax tree and uses pattern matching for other languages. You can try it in a browser, on the desktop or in a terminal.

`Python` `ast` `Flask`

<details>
<summary><strong>Try a loop puzzle</strong> · Two loops each run n times. Is that enough to say O(n²)?</summary>

**Nesting matters.** Put the loops side by side and you get 2n iterations, or O(n) time. Nest one inside the other and the inner body runs n² times.

```python
for i in range(n):
    for j in range(n):
        pass
```

For n = 3, the nine squares in the banner represent the nine visits to the inner body. The loops use O(1) auxiliary space.

</details>

[Parser](https://github.com/mqutubm/Complexity-Analyzer/blob/main/complexity_analyzer/analyzer/parsers.py) · [Complexity engine](https://github.com/mqutubm/Complexity-Analyzer/blob/main/complexity_analyzer/analyzer/complexity.py)

<a href="https://github.com/mqutubm/Asclepius"><img src="./asclepius.svg" width="100%" alt="Asclepius / Android prototype • Health logging and reminders" /></a>

[**Asclepius**](https://github.com/mqutubm/Asclepius) is an Android health companion prototype. In the demo account, you can log wellness data, schedule medication reminders and try a simulated wearable connection.

`Kotlin` `Jetpack Compose` `AlarmManager`

<details>
<summary><strong>Under the hood</strong> · What keeps an edited reminder from firing twice?</summary>

The scheduler derives a request code from the reminder's saved ID. Editing the time keeps that ID, so Android can replace the existing alarm. The save flow and the receiver that runs after a reboot both use the same scheduler.

</details>

[Reminder scheduler](https://github.com/mqutubm/Asclepius/blob/main/core/reminder/src/main/java/com/health/companion/core/reminder/MedicationReminderScheduler.kt) · [Reboot handling](https://github.com/mqutubm/Asclepius/blob/main/app/src/main/java/com/health/companion/BootRescheduleReceiver.kt)

<a href="https://github.com/mqutubm/iris-data-exploration"><img src="./iris.svg" width="100%" alt="Iris / Petal length on the horizontal axis and width on the vertical axis. Setosa forms a separate cluster, while versicolor and virginica overlap." /></a>

[**Iris data exploration**](https://github.com/mqutubm/iris-data-exploration/blob/main/eda_on_iris_pt2.ipynb) asks how much you can tell about a flower from its petals alone.

The plot above uses all 150 observations from the notebook. Read petal length across and width upwards. Setosa (mint) stands apart, while versicolor (orange) and virginica (purple) overlap.

`Jupyter` `Matplotlib` `scikit-learn`

## What I'm exploring

I'm learning how to evaluate anomaly detection models. In Reconcile, for instance, I'd like to know which unusual invoices the model catches that the rules miss, and how often those extra alerts help a reviewer.

If you've worked on a similar problem, [I'd love to hear how you tested it](https://www.linkedin.com/in/mohammed-qutubuddin-mohtashim).
