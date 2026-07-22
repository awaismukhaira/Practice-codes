### 1. Leap Year Checker

```mermaid
flowchart TD
    Start([Start]) --> Input[Call isLeapYear with 2024]
    Input --> Cond{{"(year % 400 == 0) OR<br>(year % 4 == 0 AND year % 100 != 0)"}}
    Cond -- True --> ReturnTrue[Return true]
    Cond -- False --> ReturnFalse[Return false]
    ReturnTrue --> Print[Print result to console]
    ReturnFalse --> Print
    Print --> End([End])

```

---

### 2. Sum of Array Elements

```mermaid
flowchart TD
    Start([Start]) --> InputN[/Read array size N/]
    InputN --> InitArr[Declare scores array of size N]
    InitArr --> LoopReadInit[i = 0]
    
    LoopReadInit --> CondRead{i < N}
    CondRead -- True --> ReadElem[/Read scores[i]/]
    ReadElem --> IncRead[i++]
    IncRead --> CondRead
    
    CondRead -- False --> CallFunc[Call sumofarr with scores and N]
    CallFunc --> InitSum[sum = 0, i = 0]
    
    InitSum --> CondSum{i < N}
    CondSum -- True --> AddSum[sum = sum + scores[i]]
    AddSum --> IncSum[i++]
    IncSum --> CondSum
    
    CondSum -- False --> ReturnSum[Return sum]
    ReturnSum --> PrintSum[/Print sum of test score/]
    PrintSum --> End([End])

```

---

### 3. Celsius to Fahrenheit Converter

```mermaid
flowchart TD
    Start([Start]) --> Prompt[/Prompt and read temperature in Celsius/]
    Prompt --> CallFunc[Call celsiusToFahrenheit]
    CallFunc --> Calc["fahren = (temp * 9 / 5) + 32"]
    Calc --> ReturnF[Return fahren]
    ReturnF --> Print[/Print temperature in Fahrenheit/]
    Print --> End([End])

```

---

### 4. Find 2nd Lowest & 2nd Highest Score

> **Note:** This program uses Bubble Sort inside `calculate2low` to sort the array in ascending order before returning the elements.

```mermaid
flowchart TD
    Start([Start]) --> InputN[/Read array size N/]
    InputN --> ReadArr[/Read N elements into scores array/]
    
    ReadArr --> CallLow[Call calculate2low]
    
    subgraph BubbleSort [Bubble Sort Array]
        CallLow --> Loop1Init[i = 0]
        Loop1Init --> Cond1{i < N}
        Cond1 -- True --> Loop2Init[j = 0]
        Loop2Init --> Cond2{j < N - 1}
        
        Cond2 -- True --> Comp{scores[j] > scores[j+1]}
        Comp -- True --> Swap["Swap scores[j] and scores[j+1]"]
        Comp -- False --> IncJ[j++]
        Swap --> IncJ
        IncJ --> Cond2
        
        Cond2 -- False --> IncI[i++]
        IncI --> Cond1
    end

    Cond1 -- False --> Return2ndLow[Return scores[1]]
    Return2ndLow --> CallHigh[Call calculate2high]
    CallHigh --> Return2ndHigh[Return scores[N-2]]
    Return2ndHigh --> Print[/Print 2nd lowest and 2nd highest/]
    Print --> End([End])

```

---

### 5. Sort Character Array (Bubble Sort)

```mermaid
flowchart TD
    Start([Start]) --> InitWord["Initialize word array = {'a', 'w', 'a', 'i', 's'}"]
    InitWord --> CallSort[Call sort function]
    
    CallSort --> Loop1Init[i = 0]
    Loop1Init --> Cond1{i < 5}
    Cond1 -- True --> Loop2Init[j = 0]
    
    Loop2Init --> Cond2{j < 4}
    Cond2 -- True --> Comp{word[j] > word[j+1]}
    Comp -- True --> Swap["Swap word[j] and word[j+1]"]
    Comp -- False --> IncJ[j++]
    Swap --> IncJ
    IncJ --> Cond2
    
    Cond2 -- False --> IncI[i++]
    IncI --> Cond1
    
    Cond1 -- False --> PrintInit[Print 'Sorted Array:']
    PrintInit --> PrintLoopInit[i = 0]
    PrintLoopInit --> PrintCond{i < 5}
    
    PrintCond -- True --> PrintChar[/Print word[i]/]
    PrintChar --> IncPrint[i++]
    IncPrint --> PrintCond
    
    PrintCond -- False --> End([End])

```

---

### 6. Vowel Counter

> **Note:** A tiny fix was accounted for in the flowchart where your code had `'u'` written twice (`word[i]=='u'||word[i]=='u'`), which checks for lowercase `'u'` and uppercase `'U'`.

```mermaid
flowchart TD
    Start([Start]) --> InputWord[/Read string into word array/]
    InputWord --> CallFunc[Call vowelcount function]
    CallFunc --> InitCount[count = 0, i = 0]
    
    InitCount --> CheckNull{word[i] != '\0'}
    CheckNull -- True --> CheckVowel{"Is word[i] a vowel?<br>(A, E, I, O, U - case insensitive)"}
    
    CheckVowel -- True --> IncCount[count++]
    CheckVowel -- False --> IncI[i++]
    IncCount --> IncI
    IncI --> CheckNull
    
    CheckNull -- False --> ReturnCount[Return count]
    ReturnCount --> Print[/Print total vowel count/]
    Print --> End([End])

```
