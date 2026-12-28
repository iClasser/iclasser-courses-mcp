<!-- Generated from the live server. Changes made here are overwritten: open an issue instead. -->

# Lesson blocks

A lesson has sections, and a section has blocks. The full schemas are in [blocks.json](../blocks.json); apps read them with `get_block_schema`.

## Paragraph

**Paragraph.** A paragraph of lesson text. Simple inline HTML and $LaTeX$ formulas.

```json
{
  "type": "Paragraph",
  "text": "Photosynthesis turns <strong>light</strong> into chemical energy: $6CO_2 + 6H_2O \\rightarrow C_6H_{12}O_6 + 6O_2$."
}
```

## ParaHeading

**Headline.** A section heading inside the lesson. Plain text.

```json
{
  "type": "ParaHeading",
  "text": "How plants make food"
}
```

## Blockquote

**Blockquote.** A highlighted note, tip or quote. Simple inline HTML.

```json
{
  "type": "Blockquote",
  "text": "<strong>Key idea:</strong> plants need light, water and carbon dioxide.",
  "props": {
    "green": true
  }
}
```

## ListItems

**List.** A bulleted or numbered list, with an optional title.

```json
{
  "type": "ListItems",
  "title": "You will need",
  "listItems": [
    {
      "text": "Light"
    },
    {
      "text": "Water"
    }
  ],
  "props": {
    "ordered": false
  }
}
```

## Table

**Table.** A table of text cells. The first row is the header when props.headerRow is true.

```json
{
  "type": "Table",
  "rows": [
    [
      {
        "text": "Planet"
      },
      {
        "text": "Moons"
      }
    ],
    [
      {
        "text": "Earth"
      },
      {
        "text": "1"
      }
    ]
  ],
  "props": {
    "headerRow": true,
    "zebra": true
  }
}
```

## FourTrix

**Cross Lines.** A grid of titled boxes divided by cross lines (e.g. a 2×2 comparison).

```json
{
  "type": "FourTrix",
  "rows": [
    [
      {
        "title": "Strengths",
        "text": "Fast"
      },
      {
        "title": "Weaknesses",
        "text": "Costly"
      }
    ],
    [
      {
        "title": "Opportunities",
        "text": "New markets"
      },
      {
        "title": "Threats",
        "text": "Competition"
      }
    ]
  ]
}
```

## grid

**Grid.** Buttons/cards that each open a short explanation. Good for key ideas, letters, vocabulary.

```json
{
  "type": "grid",
  "title": "Three states of matter",
  "gridItems": [
    {
      "title": "Solid",
      "text": "Keeps its shape."
    },
    {
      "title": "Liquid",
      "text": "Takes the shape of its container."
    }
  ]
}
```

## MultiChoiceQuestions

**Multi Choice.** A quiz of multiple-choice questions (up to 4 choices each), scored and tracked.

```json
{
  "type": "MultiChoiceQuestions",
  "title": "Check your understanding",
  "questionItems": [
    {
      "question": "What is $2 + 2$?",
      "ifCorrect": "Right!",
      "ifIncorrect": "2 + 2 = 4.",
      "choices": {
        "choice1": {
          "type": "text",
          "text": "3",
          "isCorrect": false
        },
        "choice2": {
          "type": "text",
          "text": "4",
          "isCorrect": true
        },
        "choice3": {
          "type": "text",
          "text": "5",
          "isCorrect": false
        },
        "choice4": {
          "type": "math",
          "mathTex": "\\sqrt{9}",
          "isCorrect": false
        }
      }
    }
  ]
}
```

## QuestionAnswer

**Q&A.** An open question students answer in writing (or in code when props.language is a programming language).

```json
{
  "type": "QuestionAnswer",
  "props": {
    "question": "Explain in your own words why leaves are green.",
    "label": "Mention chlorophyll.",
    "language": "text"
  }
}
```

## codeblockprismjs

**Inline Code Syntax Highlighter.** Read-only code with syntax highlighting. The default choice for showing code.

```json
{
  "type": "codeblockprismjs",
  "code": "const total = a + b;",
  "props": {
    "language": "javascript"
  }
}
```

## CodeBlock

**VS Code Syntax.** Code in a VS Code style editor (read-only unless props.canEdit).

```json
{
  "type": "CodeBlock",
  "code": "print(\"hello\")",
  "props": {
    "lang": "python"
  }
}
```

## CodeBlockEditable

**Editable Text or Code.** A box students type into, starting from the given text (practice / type-over).

```json
{
  "type": "CodeBlockEditable",
  "code": "Type the sentence again here.",
  "props": {
    "typeOver": true
  }
}
```

## CodeBtnTabs

**Code Tabs.** Several code snippets shown as tabs (e.g. HTML / CSS / JS of one example).

```json
{
  "type": "CodeBtnTabs",
  "items": [
    {
      "label": "HTML",
      "code": "<h1>Hi</h1>",
      "props": {
        "lang": "html"
      }
    },
    {
      "label": "CSS",
      "code": "h1 { color: red; }",
      "props": {
        "lang": "css"
      }
    }
  ]
}
```

## MathItem

**Math.** Displayed formulas (LaTeX), one per line; good for step-by-step working.

```json
{
  "type": "MathItem",
  "mathItems": [
    {
      "latex": "c^2 = a^2 + b^2"
    },
    {
      "latex": "c = \\sqrt{a^2 + b^2}"
    }
  ]
}
```

## Image

**Image.** A picture from an https URL, with alt text.

```json
{
  "type": "Image",
  "props": {
    "src": "https://example.com/leaf.png",
    "alt": "A green leaf in sunlight",
    "width": "xl",
    "center": true
  }
}
```

## VIDEO

**Video.** A video file (mp4) from an https URL.

```json
{
  "type": "VIDEO",
  "props": {
    "src": "https://example.com/lesson.mp4"
  }
}
```

## YOUTUBE

**YouTube.** An embedded YouTube video.

```json
{
  "type": "YOUTUBE",
  "props": {
    "src": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
  }
}
```

## Line

**Line.** A horizontal divider.

```json
{
  "type": "Line",
  "props": {
    "type": "dashed",
    "color": "gray"
  }
}
```

## SpeedReading

**Speed Reading.** Shows a text word by word at a set speed, for reading practice.

```json
{
  "type": "SpeedReading",
  "text": "The quick brown fox jumps over the lazy dog.",
  "props": {
    "wordsPerMinute": 180
  }
}
```

## AudioCard

**Audio.** An audio player (mp3/wav from an https URL) with a title.

```json
{
  "type": "AudioCard",
  "title": "Listen: greetings",
  "props": {
    "src": "https://example.com/hello.mp3"
  }
}
```

## PercentageCard

**Percentage.** Statistics shown as percentage charts (donut, bar, gauge…).

```json
{
  "type": "PercentageCard",
  "title": "Earth’s surface",
  "cardItems": [
    {
      "text": "Water",
      "value": 71
    },
    {
      "text": "Land",
      "value": 29
    }
  ],
  "props": {
    "style": "donut"
  }
}
```

## BarChart

**Bar Chart.** A simple bar chart of labelled values.

```json
{
  "type": "BarChart",
  "props": {
    "title": "Rainfall (mm)",
    "showTitle": true,
    "base": 120,
    "bars": [
      {
        "label": "Jan",
        "value": 80
      },
      {
        "label": "Feb",
        "value": 60
      }
    ]
  }
}
```

## LottieBlock

**Animation.** A Lottie animation from an https .json URL.

```json
{
  "type": "LottieBlock",
  "props": {
    "url": "https://example.com/animation.json",
    "loop": true,
    "size": "md"
  }
}
```

## FlashCards

**Flash Cards.** Cards with a front (term/question) and a back (meaning/answer) that flip.

```json
{
  "type": "FlashCards",
  "props": {
    "flashcards": [
      {
        "front": "Photosynthesis",
        "back": "How plants make food from light"
      }
    ]
  }
}
```

## MatchingPairs

**Matching Pairs.** Students match each left item with its right item (shown shuffled).

```json
{
  "type": "MatchingPairs",
  "props": {
    "pairs": [
      {
        "left": {
          "text": "H₂O"
        },
        "right": {
          "text": "Water"
        }
      },
      {
        "left": {
          "text": "CO₂"
        },
        "right": {
          "text": "Carbon dioxide"
        }
      }
    ]
  }
}
```

## WordSound

**Word Sound.** Single words read aloud, one per slide (phonics, vocabulary, young learners).

```json
{
  "type": "WordSound",
  "props": {
    "slides": [
      {
        "word": "apple"
      },
      {
        "word": "ball"
      }
    ]
  }
}
```

## CountingGame

**Counting Game.** Early math activities with pictures: counting, adding, tens and ones, clocks, coins, graphs, measuring, shapes, sorting and more.

```json
{
  "type": "CountingGame",
  "props": {
    "questions": [
      {
        "question": "How many {objects} are there?",
        "object": "apples",
        "count": 3,
        "wrong": [
          2,
          4,
          5
        ]
      },
      {
        "question": "How many {objects} are on the frame?",
        "object": "circles",
        "color": "#a855f7",
        "count": 13,
        "answer": "text",
        "layout": "frame"
      },
      {
        "kind": "place",
        "question": "Put {number} {objects} in the picture.",
        "object": "basketballs",
        "objectName": "toys",
        "count": 3,
        "trayCount": 5,
        "moreObjects": [
          "kites",
          "teddy bears"
        ],
        "othersCount": true,
        "scene": "beach"
      },
      {
        "kind": "group",
        "question": "Which group has {number} {objects}?",
        "object": "triangles",
        "color": "#22c55e",
        "count": 3,
        "wrong": [
          1
        ],
        "layout": "scatter"
      },
      {
        "kind": "order",
        "question": "Put these numbers in order from least to greatest.",
        "numbers": [
          5,
          2,
          4,
          1,
          3
        ]
      },
      {
        "kind": "next",
        "question": "Count. What number comes next?",
        "sequence": [
          1,
          2,
          3,
          4
        ],
        "wrong": [
          2,
          1,
          5
        ]
      },
      {
        "kind": "next",
        "question": "Count backward from 11. What numbers come next?",
        "sequence": [
          11,
          10,
          9,
          8
        ],
        "gaps": 3,
        "wrongRows": [
          [
            9,
            8,
            7
          ]
        ]
      },
      {
        "kind": "tens",
        "question": "Count by tens. How many {first} are there?",
        "amount": 30,
        "show": "plates",
        "tapTens": true,
        "picture": "cookies",
        "wrong": [
          3,
          20,
          40
        ]
      },
      {
        "kind": "name",
        "question": "How are these shapes the same?",
        "pictures": [
          {
            "object": "triangles",
            "color": "#ec4899"
          },
          {
            "object": "right triangles",
            "color": "#22c55e"
          }
        ],
        "answers": [
          {
            "text": "Both have 3 sides.",
            "right": true
          },
          {
            "text": "Both have a curved part."
          }
        ]
      },
      {
        "kind": "name",
        "question": "How do you write sixteen using digits?",
        "pictures": [],
        "answers": [
          {
            "text": "16",
            "right": true
          },
          {
            "text": "12"
          },
          {
            "text": "46"
          }
        ]
      },
      {
        "kind": "shape",
        "question": "Which shape is in the top right?",
        "grid": true,
        "shapes": [
          "stars",
          "crosses",
          {
            "object": "hearts",
            "right": true
          },
          "squares",
          "circles",
          "triangles",
          "rectangles",
          "hexagons",
          "spades"
        ]
      },
      {
        "kind": "line",
        "question": "Write the missing number.",
        "sequence": [
          5,
          6,
          7,
          8,
          9,
          10,
          11
        ],
        "blank": 4
      },
      {
        "question": "How many {objects} are there?",
        "object": "apples",
        "count": 4,
        "moreObjects": [
          "bananas"
        ],
        "moreCount": 3
      },
      {
        "kind": "pick",
        "question": "Pick every {number}.",
        "choices": [
          4,
          2,
          4,
          1,
          3,
          4
        ],
        "target": 4
      },
      {
        "kind": "hear",
        "question": "Press play. What number do you hear?",
        "heard": 2,
        "sound": "https://example.com/two.mp3",
        "wrong": [
          1,
          3
        ]
      },
      {
        "kind": "ordinal",
        "question": "Which picture is {number}?",
        "row": [
          "bears",
          "bears",
          "trains",
          "airplanes",
          "airplanes"
        ],
        "place": 4
      },
      {
        "kind": "compare",
        "question": "Which group has more?",
        "groups": [
          {
            "object": "star shapes",
            "color": "#a855f7",
            "count": 2
          },
          {
            "object": "squares",
            "color": "#22c55e",
            "count": 3
          }
        ]
      },
      {
        "kind": "compare",
        "compare": "enough",
        "question": "Are there enough {second} for all the {first}?",
        "groups": [
          {
            "object": "snowmen",
            "count": 4
          },
          {
            "object": "carrots",
            "count": 4
          }
        ]
      },
      {
        "kind": "larger",
        "question": "Which number is largest?",
        "numbers": [
          2,
          4,
          5
        ]
      },
      {
        "kind": "pattern",
        "question": "Copy the pattern.",
        "unit": [
          {
            "object": "crosses",
            "color": "#a855f7",
            "small": true
          },
          {
            "object": "crosses",
            "color": "#a855f7"
          }
        ],
        "shown": 6,
        "copy": true
      },
      {
        "kind": "sort",
        "question": "Sort the shapes by color.",
        "things": [
          {
            "object": "hearts",
            "color": "#eab308"
          },
          {
            "object": "circles",
            "color": "#3b82f6"
          },
          {
            "object": "squares",
            "color": "#eab308"
          }
        ],
        "bins": [
          {
            "key": "yellow",
            "name": "sunny"
          }
        ]
      },
      {
        "kind": "sort",
        "sortBy": "hand",
        "question": "Sort the pictures.",
        "things": [
          {
            "object": "dogs",
            "box": "animals"
          },
          {
            "object": "bananas",
            "box": "food"
          },
          {
            "object": "cats",
            "box": "animals"
          }
        ],
        "plainBins": true,
        "sounds": {
          "animals": "https://example.com/animals.mp3",
          "food": "https://example.com/food.mp3"
        }
      },
      {
        "kind": "alike",
        "question": "Which is different?",
        "find": "different",
        "cards": [
          {
            "object": "hearts",
            "color": "#22c55e",
            "small": true
          },
          {
            "object": "squares",
            "color": "#22c55e"
          },
          {
            "object": "squares",
            "color": "#22c55e"
          },
          {
            "object": "squares",
            "color": "#22c55e"
          }
        ]
      },
      {
        "kind": "alike",
        "question": "Which two are exactly the same?",
        "find": "same",
        "cards": [
          {
            "object": "circles",
            "color": "#22c55e"
          },
          {
            "object": "circles",
            "color": "#3b82f6"
          },
          {
            "object": "star shapes",
            "color": "#22c55e"
          },
          {
            "object": "circles",
            "color": "#3b82f6"
          }
        ]
      },
      {
        "kind": "build",
        "question": "Use cubes to show {number}.",
        "count": 5,
        "cubeColor": "#3b82f6"
      },
      {
        "kind": "math",
        "question": "Add.",
        "a": 3,
        "b": 1,
        "wrong": [
          2,
          5
        ]
      },
      {
        "kind": "math",
        "math": "story",
        "question": "Read the story. How many are there now?",
        "a": 3,
        "b": 1,
        "pair": [
          "elephants",
          "elephants"
        ],
        "story": [
          "There are 3 elephants.",
          "Then, 1 elephant joins them."
        ],
        "scene": "meadow",
        "answer": "text"
      },
      {
        "kind": "math",
        "math": "picture",
        "question": "Which picture shows {first} − {second} = {number}?",
        "a": 5,
        "b": 4,
        "minus": true,
        "pair": [
          "apples",
          "apples"
        ],
        "others": [
          {
            "a": 5,
            "b": 2
          }
        ]
      },
      {
        "kind": "name",
        "question": "Is this shape flat or solid?",
        "picture": {
          "object": "spheres",
          "color": "#3b82f6"
        },
        "answers": [
          {
            "text": "flat"
          },
          {
            "text": "solid",
            "right": true
          }
        ]
      },
      {
        "kind": "spot",
        "question": "Which one is below the table?",
        "scene": "table",
        "spots": [
          {
            "object": "baseballs",
            "x": 60,
            "y": 13,
            "size": 10
          },
          {
            "object": "teddy bears",
            "x": 45,
            "y": 80,
            "size": 14,
            "right": true
          }
        ]
      },
      {
        "kind": "where",
        "question": "Which picture shows the {first} {number} the {second}?",
        "pair": [
          "dogs",
          "buses"
        ],
        "relation": "behind",
        "places": [
          "front"
        ]
      },
      {
        "kind": "shape",
        "question": "Which one is longer?",
        "column": true,
        "shapes": [
          {
            "object": "trains",
            "w": 100,
            "h": 60,
            "right": true
          },
          {
            "object": "trains",
            "w": 55,
            "h": 60
          }
        ]
      },
      {
        "question": "How many {objects} are there?",
        "object": "cats",
        "count": 0,
        "layout": "frame"
      },
      {
        "kind": "math",
        "question": "Fill in the missing number.",
        "a": 10,
        "b": 7,
        "ask": "b",
        "flip": true,
        "plain": true,
        "answer": "text"
      },
      {
        "kind": "math",
        "math": "make",
        "question": "How do you make {number}?",
        "a": 1,
        "b": 1,
        "others": [
          {
            "a": 3,
            "b": 1
          },
          {
            "a": 2,
            "b": 1
          }
        ]
      },
      {
        "kind": "math",
        "math": "related",
        "question": "{first} + {second} = {number}. What else does the picture show?",
        "a": 3,
        "b": 1
      },
      {
        "kind": "math",
        "math": "write",
        "question": "Read the story. Write an addition sentence for it.",
        "a": 2,
        "b": 3,
        "storyShown": true,
        "pair": [
          "dogs",
          "dogs"
        ],
        "story": [
          "There are 2 dogs.",
          "3 more dogs come."
        ],
        "scene": "meadow"
      },
      {
        "kind": "math",
        "math": "split",
        "question": "Show a different way to make {number}.",
        "a": 3,
        "b": 2
      },
      {
        "kind": "build",
        "question": "Use cubes to show a number greater than {number}.",
        "count": 7,
        "than": "more"
      },
      {
        "kind": "tens",
        "question": "What number is shown?",
        "amount": 64,
        "wrong": [
          46,
          54,
          65
        ]
      },
      {
        "kind": "tens",
        "question": "How many tens and ones are there?",
        "amount": 14,
        "show": "frames",
        "picture": {
          "object": "circles",
          "color": "#ef4444"
        },
        "askTens": true
      },
      {
        "kind": "chart",
        "question": "Fill in the missing numbers.",
        "upTo": 30,
        "blanks": [
          7,
          18,
          29
        ]
      },
      {
        "kind": "clock",
        "question": "What time does the clock show?",
        "time": "5:00",
        "otherTimes": [
          "6:00",
          "12:00"
        ]
      },
      {
        "kind": "graph",
        "question": "Which has the most?",
        "groups": [
          {
            "object": "apples",
            "count": 2
          },
          {
            "object": "bananas",
            "count": 5
          },
          {
            "object": "grapes",
            "count": 3
          }
        ]
      },
      {
        "kind": "measure",
        "question": "How many cubes long is the {first}?",
        "picture": {
          "object": "long pencils",
          "color": "#eab308"
        },
        "long": 6
      },
      {
        "kind": "coins",
        "question": "How much money is there?",
        "coins": [
          "dime",
          "nickel",
          "penny",
          "penny"
        ],
        "realCoins": true,
        "wrong": [
          16,
          22,
          12
        ]
      },
      {
        "kind": "pattern",
        "question": "What row comes next in the pattern?",
        "unit": [
          "circles",
          "squares"
        ],
        "grow": true,
        "growRows": 3
      },
      {
        "kind": "sort",
        "venn": true,
        "question": "Put the pictures in the Venn diagram.",
        "plainBins": true,
        "bins": [
          {
            "key": "green"
          },
          {
            "key": "triangles"
          }
        ],
        "things": [
          {
            "object": "squares",
            "color": "#22c55e",
            "box": "green"
          },
          {
            "object": "triangles",
            "color": "#3b82f6",
            "box": "triangles"
          },
          {
            "object": "triangles",
            "color": "#22c55e",
            "box": "both"
          }
        ]
      },
      {
        "kind": "shape",
        "question": "Which picture shows equal parts?",
        "shapes": [
          "rectangles in unequal parts",
          {
            "object": "circles in halves",
            "right": true
          }
        ]
      },
      {
        "kind": "fill",
        "question": "Use {number} pieces to fill in the shape.",
        "puzzle": "house",
        "spare": 1
      },
      {
        "kind": "shape",
        "question": "Pick all the shapes with {number} sides.",
        "shapes": [
          "rectangles",
          "pentagons",
          "squares",
          {
            "object": "right triangles",
            "color": "#3b82f6",
            "turn": 90
          }
        ],
        "sides": 4,
        "all": true
      }
    ],
    "wrongHelp": {
      "text": "Touch each one as you count.",
      "object": "circles",
      "count": 5,
      "perRow": 5
    }
  }
}
```

## MathPractice

**Grade 1–2 Math.** Grade 1 and 2 math in steps: adding, subtracting, word problems, comparing, equations, counting, skip-counting, equal groups, number words, place value, larger numbers, money, time, calendars, graphs, measuring length, patterns, flat and solid shapes, equal parts and fractions, and area, with number lines and charts, tables, ten frames, cubes, place-value blocks and bar models.

```json
{
  "type": "MathPractice",
  "props": {
    "questions": [
      {
        "steps": [
          {
            "text": "Add.",
            "picture": {
              "kind": "cubes",
              "counts": [
                3,
                2
              ]
            },
            "answer": {
              "kind": "fill",
              "lines": [
                "3 + 2 = [5]"
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Which number line shows 9 + 2?",
            "answer": {
              "kind": "choose",
              "cards": [
                {
                  "picture": {
                    "kind": "line",
                    "from": 0,
                    "to": 12,
                    "start": 9,
                    "jumps": [
                      2
                    ]
                  },
                  "right": true
                },
                {
                  "picture": {
                    "kind": "line",
                    "from": 0,
                    "to": 12,
                    "start": 2,
                    "jumps": [
                      7
                    ]
                  }
                }
              ]
            }
          },
          {
            "text": "Now add.",
            "answer": {
              "kind": "fill",
              "lines": [
                "9 + 2 = [11]"
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Mia has 5 apples. Sam gives Mia 2 more. How many apples does Mia have now?",
            "picture": {
              "kind": "objects",
              "groups": [
                {
                  "object": "apples",
                  "count": 5
                },
                {
                  "object": "apples",
                  "count": 2
                }
              ]
            },
            "answer": {
              "kind": "fill",
              "lines": [
                "[7]"
              ],
              "unit": "apples"
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "How many more does Omar have?",
            "picture": {
              "kind": "bar",
              "compare": true,
              "parts": [
                {
                  "n": 7,
                  "label": "Omar"
                },
                {
                  "n": 4,
                  "label": "Lena"
                }
              ],
              "hide": "diff"
            },
            "answer": {
              "kind": "fill",
              "lines": [
                "7 − 4 = [3]"
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Sort the facts.",
            "answer": {
              "kind": "sort",
              "boxes": [
                {
                  "math": "7"
                },
                {
                  "math": "8"
                }
              ],
              "cards": [
                {
                  "math": "3 + 4",
                  "box": 0
                },
                {
                  "math": "6 + 2",
                  "box": 1
                },
                {
                  "math": "9 − 2",
                  "box": 0
                }
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "How much money is there?",
            "picture": {
              "kind": "money",
              "counts": {
                "one": 2,
                "dime": 2,
                "penny": 1
              }
            },
            "answer": {
              "kind": "fill",
              "lines": [
                "$ [2.21]"
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "How many more children chose dogs than cats?",
            "picture": {
              "kind": "graph",
              "type": "bar",
              "data": [
                {
                  "label": "Cats",
                  "n": 4
                },
                {
                  "label": "Dogs",
                  "n": 6
                },
                {
                  "label": "Fish",
                  "n": 2
                }
              ],
              "title": {
                "label": "Favorite pets"
              }
            },
            "answer": {
              "kind": "fill",
              "lines": [
                "6 − 4 = [2]"
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Choose every quadrilateral.",
            "answer": {
              "kind": "choose",
              "all": true,
              "cards": [
                {
                  "picture": {
                    "kind": "shapes",
                    "items": [
                      {
                        "shape": "kite"
                      }
                    ]
                  },
                  "right": true
                },
                {
                  "picture": {
                    "kind": "shapes",
                    "items": [
                      {
                        "shape": "trapezoid"
                      }
                    ]
                  },
                  "right": true
                },
                {
                  "picture": {
                    "kind": "shapes",
                    "items": [
                      {
                        "shape": "pentagon"
                      }
                    ]
                  }
                }
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Draw lines to cut the square into fourths.",
            "answer": {
              "kind": "build",
              "make": "cut",
              "shape": "square",
              "n": 4
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Show two different ways to make 7.",
            "answer": {
              "kind": "fill",
              "any": true,
              "lines": [
                "[3] + [4] = 7",
                "[5] + [2] = 7"
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "How many more make 10? Fill the frame.",
            "answer": {
              "kind": "build",
              "make": "frame",
              "n": 7,
              "more": 3
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Is this true or false?",
            "picture": {
              "kind": "equation",
              "lines": [
                "8 − 3 = 6"
              ]
            },
            "answer": {
              "kind": "choose",
              "keepOrder": true,
              "cards": [
                {
                  "text": "True"
                },
                {
                  "text": "False",
                  "right": true
                }
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "How many tens and ones are there?",
            "picture": {
              "kind": "blocks",
              "groups": [
                {
                  "tens": 4,
                  "ones": 7
                }
              ]
            },
            "answer": {
              "kind": "fill",
              "lines": [
                "47 = [4] tens + [7] ones"
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Add.",
            "answer": {
              "kind": "fill",
              "column": true,
              "lines": [
                "46 + 37 = [8][3]"
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Use the number line to find 37 + 24. Where does each jump land?",
            "answer": {
              "kind": "build",
              "make": "landings",
              "start": 37,
              "jumps": [
                20,
                4
              ]
            }
          },
          {
            "text": "Now add.",
            "answer": {
              "kind": "fill",
              "lines": [
                "37 + 24 = [61]"
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Count forward by 5. Which numbers come next?",
            "answer": {
              "kind": "build",
              "make": "sequence",
              "start": 15,
              "by": 5,
              "count": 6,
              "blanks": [
                3,
                4,
                5
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Press every even number.",
            "answer": {
              "kind": "build",
              "make": "mark",
              "from": 10,
              "to": 20,
              "right": [
                10,
                12,
                14,
                16,
                18,
                20
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Each car has 4 wheels. Complete the table.",
            "answer": {
              "kind": "build",
              "make": "table",
              "heads": [
                {
                  "label": "Cars"
                },
                {
                  "label": "Wheels"
                }
              ],
              "rows": [
                [
                  1,
                  4
                ],
                [
                  2,
                  8
                ],
                [
                  3,
                  12
                ]
              ],
              "blanks": [
                "2.1"
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Write an addition sentence for the groups.",
            "picture": {
              "kind": "equal",
              "object": "apples",
              "n": 3,
              "each": 4,
              "layout": "circles"
            },
            "answer": {
              "kind": "fill",
              "lines": [
                "[4] + [4] + [4] = [12]"
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Put the numbers in order, the least first.",
            "answer": {
              "kind": "order",
              "cards": [
                {
                  "math": "207"
                },
                {
                  "math": "270"
                },
                {
                  "math": "702"
                }
              ]
            }
          }
        ]
      },
      {
        "steps": [
          {
            "text": "Write the number in words.",
            "answer": {
              "kind": "fill",
              "typed": true,
              "lines": [
                "14 = [fourteen]"
              ]
            }
          }
        ]
      }
    ],
    "wrongHelp": {
      "text": "Use cubes or your fingers to help you."
    }
  }
}
```

## D2Diagram

**D2 Diagram.** A boxes-and-arrows diagram written in D2 (flows, systems, hierarchies, sequence diagrams).

```json
{
  "type": "D2Diagram",
  "props": {
    "code": "direction: right\nsun: Sunlight -> leaf: Leaf\nleaf -> sugar: Glucose"
  }
}
```

## VideoScrollFeed

**Video Feed.** Short vertical videos students swipe through.

```json
{
  "type": "VideoScrollFeed",
  "props": {
    "slides": [
      {
        "videoUrl": "https://example.com/clip1.mp4"
      }
    ]
  }
}
```

## CardArrange

**Card Arrange.** Cards, each holding a list of items students arrange.

```json
{
  "type": "CardArrange",
  "title": "Sort the animals",
  "cards": [
    {
      "title": "Mammals",
      "items": [
        {
          "text": "Dog"
        }
      ]
    },
    {
      "title": "Birds",
      "items": [
        {
          "text": "Eagle"
        }
      ]
    }
  ]
}
```

## DrawingBoard

**Draw.** A drawing made in the editor.

Can’t be written by apps. Drawings are made in the iClasser editor.

## CanvasDrawRecorder

**Draw Recorder.** A recorded drawing that plays back stroke by stroke.

Can’t be written by apps. Drawing recordings are made in the iClasser editor.
