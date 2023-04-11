# CineLearn

<p align="center">
<img src="https://user-images.githubusercontent.com/12707741/231272337-56768dc8-8fd7-480e-93c7-653e7f366ee2.png" />
</p>

## The Pitch 

Our language learning startup offers a unique and effective way to learn multiple languages through overlayed subtitles on popular TV shows and movies, making language acquisition both fun and immersive. Say goodbye to tedious language exercises and hello to learning a new language while binge-watching your favorite shows!

# The Team
 
<div style="display: flex;
align-items: center;">
<style>
        .container {
          display: flex;
          width: 100%;
          height: 300px;
          background-color: black;
          color: white;
        }
</style>
<div display="inline-block" class="container" width="160" height="200" >
<img width="150" height="150" alt="Screenshot 2023-04-11 at 3 55 14 PM" src="https://user-images.githubusercontent.com/12707741/231273587-d1408c34-1891-419d-90d8-9cfeeb278577.jpg">
<div>Jonah Kornberg</div></div>
<div display="inline-block" width="160" height="200">
<img width="150" height="150" alt="Screenshot 2023-04-11 at 3 55 15 PM" src="https://user-images.githubusercontent.com/12707741/231273668-ebaa05bc-1cd6-43f2-a785-842db88e5074.jpeg">
<div>Zachary Nowak</div>
</div>
<div width="160" height="200" display="inline-block">
<img width="150" height="150" alt="Screenshot 2023-04-11 at 3 55 16 PM" src="https://user-images.githubusercontent.com/12707741/231273709-059612ad-89b7-4ea5-b2b0-5e48d97696d8.jpeg">
<div>Karthik Natarajan</div>
</div>
<div width="160" height="200" display="inline-block">
<img width="150" height="150" alt="Screenshot 2023-04-11 at 3 55 17 PM" src="https://user-images.githubusercontent.com/12707741/231273756-557640e0-d7b4-4c54-8d0d-61c84eee1e9f.jpeg">
<div>Chaofan Chen</div>
</div>
<div width="160" height="200" display='inline-block'>
<img width="150" height="150" alt="Screenshot 2023-04-11 at 3 55 18 PM" src="https://user-images.githubusercontent.com/12707741/231274196-799dad67-44fa-436d-8f90-f879017073b1.png">
<div>Sharang Pai</div>
</div>
</div>

## The Problem

<strong>Lack of immersion:</strong> Many language learning apps focus on vocabulary and grammar, but don't provide enough exposure to real-world contexts, which can make it difficult for learners to develop practical communication skills.

<strong>Repetitive exercises:</strong>  While exercises can be effective for reinforcing learning, some language learning apps rely too heavily on repetitive exercises that can quickly become tedious and demotivating.

<strong>Ineffective for advanced learners:</strong> Language learning apps often cater to beginners, but can struggle to provide more advanced learners with the depth and complexity of materials they need to continue making progress.

## The Solution

<strong>Immersion:</strong> By providing subtitles and explanations side by side, learners are able to immerse themselves in real-world contexts and develop practical communication skills.

<strong>Engaging learning experience:</strong> Foreign cinema and TV series can be highly engaging, providing learners with a fun and interesting way to learn a new language.

<strong>Contextual learning:</strong> Learners are able to learn words and phrases in context, helping them to better understand how to use them in real-life situations.

<strong>Pronunciation and accent practice:</strong> Hearing the spoken language alongside written subtitles helps learners practice pronunciation and accent in a natural way.

## The Plan

<strong>User Research:</strong> Spend some time initially doing some initial user research to set a priority of list of features to build.

<strong> Prompt and Pedagogy Engineering:</strong> Prompt Large language models (GPT4, LLAMA etc.) with different pedagogical models (Bloom's Taxonomy) to create lesson plans for users to learn over the duration of a movie/episode.

<strong>Browser Extension:</strong> Building another streaming platform is not our goal, so a browser extension that can be applied to videos in a “teleparty-esq” way will be our goal here for simple UI. The stack is based in HTML,CSS, Javascript.

<strong>Insight generation:</strong> Develop an automated system for extracting subtitles and providing word-by-word explanations from streaming services such as Netflix, Amazon Prime, or Hulu using existing Large LLMs (GPT 3.5 API, LLAMA supported by a simple rest api run microservice in Django/Flask)
