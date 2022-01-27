* Code Sequence, Procedures/Functions, Procedural Abstraction
1. Procedures is a named group of programming instructions or codes, that may have parameters and return values. It is used to solve problems and execute more complex tasks.

2. Procedural Abstraction is one common type of abstraction that provides a name for the process and/or explains its function. For example, if a process is used to calculate the average grade and contains programming instructions. The procedural abstraction is to give this process a name like AverageGrade, so that non-programmers understand what it does without knowing how it does it.
For example: 
* Proceduce AverageGrade('grade'){
* CodeCodeCodeCode
* CodeCodeCodeCode
* CodeCodeCodeCode
* }
* 
* input type="button" value="Grade" onclick="AverageGrade();"/
* So that we create a button to calculate Average grade by using the word AverageGrade instead to type the code again. That is the example of procedural abstraction.

Example: 
> 
```<script>
        let x = 0
        const mask ="static/assets/individ_photos/alliemask.jpg"
        const nomask ="static/assets/individ_photos/allienomask.jpg"
        function facereveal(){
            if (x == 1){
                document.getElementById('face').src = mask;
                x = 0
            }
            else {
                document.getElementById('face').src = nomask;
                x = 1
            }
        }
    </script>

In this case the script is a procedure and it is abstracted with the name 'facereveal', which indicates that it flips the images on my about page to show my face without the mask.