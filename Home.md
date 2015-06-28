Dependency
----------

- [pip](https://pip.pypa.io/en/latest/installing.html)
- [npm](https://docs.npmjs.com/getting-started/installing-node)
- [bower](http://bower.io/)

Start commands
--------------

    $ git clone https://github.com/aikorea/PaperTrend.git
    $ cd PaperTrend
    $ pip install -r requirements.txt
    $ npm install
    $ bower install
    $ ./run.sh

TODO
----

1) PaperTrendWeb
- UI 작업
    - loading bar
    - filter
- 시각화 (ref: http://cs.stanford.edu/people/karpathy/cvpr2015papers/, http://jponttuset.github.io/deep-learning-scraping/)
- DB 연동

2) PaperTrendCrawler
- Spider 코드
    - http://jmlr.org/proceedings/
    - http://www.cv-foundation.org/openaccess/menu.py
    - http://www.roboticsproceedings.org/rss11/index.html
- DB 업데이트