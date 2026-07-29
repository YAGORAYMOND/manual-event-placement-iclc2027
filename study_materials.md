# Participant Tutorial and Questionnaire <br> Manual Event Placement in Live Coding Study — ICLC 2027

The task consists of 2 steps: a first fast tutorial on how to use the tool of study and then an open quiz about the experience.

## STEP 1\. SHORT TUTORIAL:

Please follow these steps (and contact back for any issue or question):

1. Download the HTML attached in the e-mail (is the coding environment). For now is called N-ary.  
2. Open it with any web browser (I’ve used Chrome for all the testing but should work anywhere)  
3. Learn the very basics: Create a track with the following command:

    ~~~~ {.bash}
    track_name > source sample_name loop 4 
    ~~~~

    - Each track needs a unique name  
    - You have the following samples preloaded:

      | Family | Name of the sample |
      | --- | :--- |
      | Percussion | `kick`(x5), `snare`(x4), `hat`(x2), `clap`, `shaker`(x2) |
      | Instruments | `guitar`, `violin`, `piano`|
      | Vocals | `choir`, `uhhh` |
      | Synths  | TBD |
      | Textures | `pink`, `vinyl`, `rain`, `conversation`, `birds`|
      | Pads | `field_c`, `city_c` |


    - The number after loop defines the loop duration, is independent in every track. You can set it to your convenience.  
    - Click CTRL+ENTER to run and CTRL+”.” to stop (as usual).  
    - To play a track you click on the bar it appears after clicking ctrl+enter (running) and the bar will be selected (contourned in yellow). Then you can click on the following keys to trigger events:  
      - `p` \= play 
      - `w` \= write 
      - `e` \= erase  
      - `Del` \= clear 
    - Still another trick: to make things more musical you can adjust the pitch. For example:
      ~~~~ {.bash}
      track1 > source guitar loop 4
      pitch 0 12 0 -7
      ~~~~ 
      Creates 4 equal regions with different pitches (12 would raise 1 octave). If the event fall in this zone the specific pitch will be used.
    - Finally, I just attach a more advanced example as is simple to understand so that you see other functions and combinations of hem: 
      ~~~~ {.bash}
          track1 > source kick loop 4

          track2 > source snare2 loop 4

          track3 > source hat loop 4
          delay .2 .8 rotate 1
          dt 100 500 rotate -1
          dfb .2 .8 rotate 2

          track4 > source guitar loop 8
          pitch 0 7 3 10 5 12 rotate 1
          delay .8 dfb .8 .5 dt 300
          reverb .4
      ~~~~ 
      (If you have the time and curiosity you can explore the full documentation in the readme of the project: [https://github.com/YAGORAYMOND/N-ary/blob/main/README.md](https://github.com/YAGORAYMOND/N-ary/blob/main/README.md) , but is not required for this study)  
   
4. **Now is the time to play with the tool for at least 5 mins**. Please try to change parameters and use it in a dynamic way. Try to compose something basic just to get an idea of the workflow.

## STEP 2\. QUIZ:

Right after trying this live coding tool with manual placement of events is time to answer some questions. To make it more simple and open just copy this template as an answer to the email and fill the empty fields:

&nbsp;&nbsp;&nbsp;&nbsp;\* The answers will be analyzed and never quoted directly with the name of the person.

&nbsp;&nbsp;&nbsp;&nbsp;\*\* Please feel free to give sincere answers. Critical and negative feedback is as useful as positive feedback.

&nbsp;&nbsp;&nbsp;&nbsp;\*\*\* Please, just answer by copying this table in the answer to this email and fill it.

<br>

### Personal info and background:

| Question | Answer |
| :---- | :---- |
| **1.** Do you want to get credit as live coder interviewed in the article or prefer to stay anonymous? <br> If so, say yes and indicate the name or alias that you want to use. |   |  
| **2.** How long have you practised live coding? (approx) |   |  
| **3.** Which live coding environments do you use most often? |   |  
| **4.** How do you normally define event timing in your live coding practice? |   |  
| **5.** Before trying N-ary, had you used a similar way of recording events in real time, either in live coding or with loopers or sequencers? If yes, please describe it briefly. |   |  
 

<br>

### Study questions: (open answers)

| Question | Answer |
| :---- | :---- |
| 1. What guided your decisions about when to place, keep, or remove events? |   |
| **2.** Did manually placing events affect how you listened to the loop? Please explain how. |   |
| **3.** How did this way of placing events affect the rhythmic structures you created? |   |
| **4.** Did this way of working make transitions between musical ideas easier, harder, or simply different? Please explain. |   |
| **5.** Compared with your usual live coding practice, what felt easier, harder, or simply different? |   |
| **6.** In which musical situations would this approach be useful or limiting? |   |
| **Optional:** What was the main limitation or frustration you encountered? Is there anything important that the previous questions did not cover? |   |


<br>

### Study ratings

**Scale:**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 = Much less  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 = Slightly less  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3 = About the same  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4 = Slightly more  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5 = Much more  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;N/A = I cannot assess this

| Question | Rating |
| :---- | :----: |
| **1.** Compared with your usual live coding practice, how much did you rely on listening when deciding event timing?<br>*(1 = Much less; 3 = About the same; 5 = Much more.)* | 1–5 |
| **2.** Compared with your usual live coding practice, how direct did your control over event timing\* feel?<br>*\*That is, control over when events occurred.*<br>*(1 = Much less direct; 3 = About the same; 5 = Much more direct.)* | 1–5 |
| **3.** Compared with your usual live coding practice, did you decide event timing more in advance or more in the moment?<br>*(1 = Much more in advance; 3 = About the same; 5 = Much more in the moment.)* | 1–5 |
| **4.** Compared with your usual live coding practice, how often did you change event positions while the loop was playing?<br>*(1 = Much less often; 3 = About the same; 5 = Much more often.)* | 1–5 |
| **5.** Compared with your usual live coding practice, how much did you think in beats or subdivisions when placing events?<br>For example, quarter notes, eighth notes, or fixed positions within the loop.<br>*(1 = Much less; 3 = About the same; 5 = Much more.)* | 1–5 |
