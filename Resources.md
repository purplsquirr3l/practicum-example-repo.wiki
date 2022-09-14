# Resources

Below are a few links that may be useful.

## Coding resources and suggestions
- [Writing Maintainable Code is a Communication Skill](https://max.engineer/maintainable-code)
- Official [Python Documentation](https://docs.python.org/3/)
- The official [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/)
- [PEP 257 – Docstring Conventions](https://peps.python.org/pep-0257/)
- [Cheat sheets](https://github.com/ehmatthes/pcc_2e/tree/master/cheat_sheets) from *Python Crash Course - Second Edition*
   - Especially note the cheat sheets on [functions](https://github.com/ehmatthes/pcc_2e/blob/master/cheat_sheets/beginners_python_cheat_sheet_pcc_functions.pdf) and [testing](https://github.com/ehmatthes/pcc_2e/blob/master/cheat_sheets/beginners_python_cheat_sheet_pcc_testing.pdf)
- [This article](https://stackoverflow.blog/2021/12/23/best-practices-for-writing-code-comments/) on code comments contains some great tips on when and why comments are needed and instructions on how to write good comments.
- For suggestions regarding how to structure one's code, check out [The Hitchhiker's Guide to Python](https://docs.python-guide.org/writing/structure/).
- To make your code cleaner, separate function definitions from the code that calls those functions. You can do this by placing the functions in a separate module from where they are called or by using a main line. [Here](https://stackoverflow.com/a/419185) is a quite detailed explanation of how and why we do the latter.
- To make your code more readable, refrain from using [magic numbers](https://en.wikipedia.org/wiki/Magic_number_\(programming\)) in your code. Instead, assign those numbers to variables so that's it is clear what they represent.

## Data structures and algorithms
Below are some resources on data structures and algorithms. As you'll see, they are often talked about in tandem because the direction of causality isn't constant. Sometimes, algorithms were developed to take advantage of the affordances of various data structures while in other cases, data structures were developed to realize the abstractions or theory as laid out in an algorithm. So, it makes sense to talk about them in relation to one another.

### Listicles
- educative's [8 data structures every Python programmer needs to know](https://www.educative.io/blog/8-python-data-structures) is probably the most approachable of the references listed here. It covers arrays, queues, stacks, various types of lists, trees, graphs, and hash tables.
- [GeeksforGeeks](https://www.geeksforgeeks.org/data-structures/) has high level explanations of some common data structures and lots of links to dig in deeper, if desired.
- If you learn by example, there's a [repository](https://github.com/TheAlgorithms/Python) on GitHub full of algorithms implemented in Python. They aren't well commented though, so this is mostly useful if you are comfortable reading Python code.

### Books
- [Problem Solving with Algorithms and Data Structures using Python](https://runestone.academy/runestone/books/published/pythonds/index.html) by Brad Miller and David Ranum is a free book that also has accompanying [YouTube videos](https://www.youtube.com/user/gjenkinslbcc) if you learn better through video.
- Pat Morin has a free textbook entitled [Open Data Structures](https://opendatastructures.org/) that might be helpful. The version with [pseudocode](https://opendatastructures.org/ods-python/) might be a good version to check out.
- If you are interested in specifically learning more about algorithms, I have heard great things about Aditya Bhargava's [Grokking Algorithms](https://livebook.manning.com/book/grokking-algorithms/). It's apparently one of the easier to follow books out there and has nice illustrations.
- If you are looking for a tome, the book that keeps coming up in recommendation lists is [Data Structures and Algorithms in Python](https://www.oreilly.com/library/view/data-structures-and/9781118290279/) by Michael T. Goodrich et al. Your library should have physical copies of this or have digital subscriptions to services that would allow you to browse it for free.
- Finally, [A First Course on Data Structures in Python](https://github.com/donsheehy/datastructures) by Donald R. Sheehy is also an option if you're looking for a free book with explanations in Python.

### Courses
There are a great deal of courses out there by the usual suspects such as Udemy, Coursera, and Udacity. Even Kaggle has some useful resources. I only call out the two following courses because it's easy to click through their materials.
- Jovian has a [Data Structures and Algorithms in Python](https://jovian.ai/learn/data-structures-and-algorithms-in-python) course with a series of videos and Jupyter notebooks that you can check out.
- [freeCodeCamp](https://www.freecodecamp.org/news/learn-algorithms-and-data-structures-in-python/) also has a course with Jupyter notebooks and several hours of YouTube videos with detailed explanations.

## Hyperparameter tuning
- [How to evaluate machine learning models: hyperparameter tuning](https://web.archive.org/web/20160701182750/http://blog.dato.com/how-to-evaluate-machine-learning-models-part-4-hyperparameter-tuning) by Alice Zheng is a nice overview on, well, hyperparameter tuning.
- [A practical introduction to grid search, random search, and Bayes search](https://towardsdatascience.com/a-practical-introduction-to-grid-search-random-search-and-bayes-search-d5580b1d941d) by B. Chen provides some code snippets to demonstrate how to use these hyperparameter tuning techniques in scikit-learn and scikit-optimize.
- [Random Search for Hyper-Parameter Optimization](http://www.jmlr.org/papers/volume13/bergstra12a/bergstra12a.pdf) by James Bergstra and Yoshua Bengio shows empirically and theoretically that randomly chosen trials are more efficient for hyperparameter optimization than trials on a grid.
- Finally in [Algorithms for Hyper-Parameter Optimization](https://papers.nips.cc/paper/2011/file/86e8f7ab32cfd12577bc2619bc635690-Paper.pdf), James Bergstra, Rémi Bardenet, Yoshua Bengio, and Balázs Kégl demonstrate that there are instances where random search isn't the best option.
