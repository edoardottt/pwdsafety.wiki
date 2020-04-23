# Welcome to the pwd-safety wiki!

This is a roadmap to this repository.


## Files

pwd-safety (Main folder)

├── eng_words_list.txt (All english words)

├── go.mod

├── go.sum

├── Images (Images used in README.md)

│   ├── CodeCogsEqn.gif

│   ├── gobadge

│   ├── logo.png

│   ├── reasonable.png

│   ├── strong.png

│   ├── veryStrong.png

│   ├── veryWeak.png

│   └── weak.png

├── Known-pwds

│   └── known-pwd.txt (List of 500k hacked passwords. Yes, only 500k, I want it lightweight)

├── LICENSE

├── main.go (Here the main and the most important function)

├── README.md

├── Tests (Test folder, you can open the files and see the testcases)

│   ├── Basic-rules_test.go

│   ├── Find-similitude_test.go

│   ├── Read-words_test.go

│   └── TestFiles

│       ├── Pwd1.txt

│       ├── Pwd2.txt

│       ├── Pwd3.txt

│       ├── Pwd4.txt

│       └── Pwd5.txt

└── utils (Utils functions used in main)

    ├── Basic-rules.go (Basic rules that the password must respect eg. uppercase, lowercase, numbers and symbols 
and length > 8)

    ├── Find-similitude.go

    ├── Math-stat.go

    ├── Random-pwd.go

    ├── Read-input.go

    ├── Read-words.go

    └── Scoring.go