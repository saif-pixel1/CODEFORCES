<h2><a href="https://codeforces.com/contest/2295/problem/C" target="_blank" rel="noopener noreferrer">2295C — Tedious Problem</a></h2>

| | |
|---|---|
| **Difficulty** | Unrated |
| **Language** | PyPy 3-64 |
| **Verdict** | ✅ Accepted |
| **Problem Link** | [Codeforces 2295C](https://codeforces.com/contest/2295/problem/C) |

## Topics
_No tags available_

---

## Problem Statement

<div class="header"><div class="title">C. Tedious Problem</div><div class="time-limit"><div class="property-title">time limit per test</div>2 seconds</div><div class="memory-limit"><div class="property-title">memory limit per test</div>256 megabytes</div><div class="input-file input-standard"><div class="property-title">input</div>standard input</div><div class="output-file output-standard"><div class="property-title">output</div>standard output</div></div><div><p>You are given an array $$$a$$$ of $$$n$$$ numbers $$$a_1, \ldots, a_n$$$ and a number $$$x$$$. You process each index $$$i$$$ from $$$1$$$ to $$$n$$$ exactly once, independently of the other indices, and choose exactly one of three actions for it: </p><ul> <li> replace $$$a_i$$$ with $$$a_i + x$$$; </li><li> replace $$$a_i$$$ with $$$a_i \cdot x$$$; </li><li> leave $$$a_i$$$ unchanged. </li></ul><p>For example, for the array $$$[1, 1, 2]$$$ and $$$x = 3$$$, it is possible to obtain, in particular, the arrays $$$[1, 1, 2]$$$, $$$[1, 3, 2]$$$, or $$$[1, 3, 6]$$$, but it is impossible to obtain $$$[5, 1, 2]$$$ or $$$[9, 1, 2]$$$.</p><p>Your task is to make the array $$$a$$$ sorted in non-decreasing order, or determine that it is impossible.</p></div><div class="input-specification"><div class="section-title">Input</div><p>Each test consists of several test cases. The first line contains an integer $$$t$$$ $$$(1 \le t \le 10^4)$$$ — the number of test cases. The description of the test cases follows.</p><p>The first line of each test case contains two integers $$$n$$$ and $$$x$$$ ($$$1 \le n \le 2 \cdot 10^5$$$, $$$1 \le x \le 10^9$$$) — the length of the array and the number used in the operations.</p><p>The second line of each test case contains $$$n$$$ integers $$$a_1, \ldots, a_n$$$ ($$$1 \le a_i \le 10^9$$$) — the elements of the array.</p><p>It is guaranteed that the sum of $$$n$$$ over all test cases does not exceed $$$2 \cdot 10^5$$$.</p></div><div class="output-specification"><div class="section-title">Output</div><p>For each test case, output a string consisting of $$$n$$$ characters. At the $$$i$$$-th position, print:</p><p>"+", if you replaced $$$a_i$$$ with $$$a_i + x$$$.</p><p>"*", if you replaced $$$a_i$$$ with $$$a_i \cdot x$$$.</p><p>"-", if you did not perform an operation on $$$a_i$$$.</p><p>If there are several valid answers, output any of them.</p><p>If it is impossible to make the array sorted in non-decreasing order, output $$$-1$$$.</p></div><div class="sample-tests"><div class="section-title">Example</div><div class="sample-test"><div class="input"><div class="title">Input<div title="Copy" data-clipboard-target="#id0009623076448813683" id="id00421914621473912" class="input-output-copier">Copy</div></div><pre data-content="7
5 1
1 1 1 1 1
5 1
2 1 1 1 1
5 1
3 1 1 1 1
5 5
1 5 2 3 5
5 7
1 5 12 4 50
3 1000000000
1000000000 999999999 999999998
4 1000000000
1000000000 999999999 999999998 999999997
" id="id0009623076448813683"><div class="test-example-line test-example-line-even test-example-line-0">7</div><div class="test-example-line test-example-line-odd test-example-line-1">5 1</div><div class="test-example-line test-example-line-odd test-example-line-1">1 1 1 1 1</div><div class="test-example-line test-example-line-even test-example-line-2">5 1</div><div class="test-example-line test-example-line-even test-example-line-2">2 1 1 1 1</div><div class="test-example-line test-example-line-odd test-example-line-3">5 1</div><div class="test-example-line test-example-line-odd test-example-line-3">3 1 1 1 1</div><div class="test-example-line test-example-line-even test-example-line-4">5 5</div><div class="test-example-line test-example-line-even test-example-line-4">1 5 2 3 5</div><div class="test-example-line test-example-line-odd test-example-line-5">5 7</div><div class="test-example-line test-example-line-odd test-example-line-5">1 5 12 4 50</div><div class="test-example-line test-example-line-even test-example-line-6">3 1000000000</div><div class="test-example-line test-example-line-even test-example-line-6">1000000000 999999999 999999998</div><div class="test-example-line test-example-line-odd test-example-line-7">4 1000000000</div><div class="test-example-line test-example-line-odd test-example-line-7">1000000000 999999999 999999998 999999997</div></pre></div><div class="output"><div class="title">Output<div title="Copy" data-clipboard-target="#id0016485395314550932" id="id008543989014016274" class="input-output-copier">Copy</div></div><pre data-content="-----
-++++
-1
--+++
---*-
-+*
-1
" id="id0016485395314550932"><div class="test-example-line test-example-line-odd test-example-line-1">-----</div><div class="test-example-line test-example-line-even test-example-line-2">-++++</div><div class="test-example-line test-example-line-odd test-example-line-3">-1</div><div class="test-example-line test-example-line-even test-example-line-4">--+++</div><div class="test-example-line test-example-line-odd test-example-line-5">---*-</div><div class="test-example-line test-example-line-even test-example-line-6">-+*</div><div class="test-example-line test-example-line-odd test-example-line-7">-1</div></pre></div></div></div><div class="note"><div class="section-title">Note</div><p>In the first example, no operations need to be performed because the array is already in the required form.</p><p>In the second example, the array becomes $$$[2, 2, 2, 2, 2]$$$, which satisfies the condition. </p><p>In the third example, consider the second element. It can be replaced either with $$$1 + 1 = 2$$$ or with $$$1 \cdot 1 = 1$$$. In either case, it remains less than $$$3$$$, so it is impossible to obtain an array in the required form.</p></div>