## 4. Architecture and Polish 
### 1. Adding UI & Level Transitions

+ UI 요소 추가

    ![UI](https://user-images.githubusercontent.com/10878990/57962871-8743e480-7957-11e9-8974-7a2854bd35eb.PNG)

    + 빈 Image 추가
        - 색깔을 Black으로 변경
        - 화면 전체 Stretch
    + Level 표시 Text 추가
        - 화면 Center에 Anchor 위치
        - Overflow 설정
    + Food 표시 Text 추가
        - 화면 Bottom에 Anchor 위치
        - Overflow 설정
    + Anchor 설정 시 'Alt' 키 누르며 설정
    + Hierarchy 상의 위치에 따라서 표시 순서 바뀜

+ UI 코드 추가
    + GameManager에 field 추가

          public float levelStartDelay = 2f;
          private Text levelText;
          private GameObject levelImage;

    + 게임 플레이 중이 아닐 때 levelImage와 levelText 표시
    + 그 외에는 foodText 표시
    + foodText는 필요한 곳에서 직접 수정
    + GameManager에 초기화 추가

          void InitGame()
          {
              doingSetup = true;
              levelImage = GameObject.Find("LevelImage");
              levelText = GameObject.Find("LevelText").GetComponent<Text>();
              levelText.text = "Day " + level;
              levelImage.SetActive(true);
              Invoke("HideLevelImage", levelStartDelay);
              ...
          }

    + GameManager에 HideLevelImage 함수 추가

          void HideLevelImage()
          {
              levelImage.SetActive(false);
              doingSetup = false;
          }

    + GameManager의 GameOver 수정

          public void GameOver()
          {
              levelText.text = "After " + level + " days, you starved.";
              levelImage.SetActive(true);
              ...
          }

    + Player에 field 추가

          public Text foodText; 
    
    + Player에 foodText 업데이트 코드 추가

          protected override void Start ()
          {
              ...
              foodText.text = "Food: " + food;
              ...
          }    

          protected override void AttemptMove <T> (int xDir, int yDir)
          {
              ...
              foodText.text = "Food: " + food;
              ...
          }

          private void OnTriggerEnter2D (Collider2D other)
          {
              ...
              else if(other.tag == "Food")
              {
                  ...
                  foodText.text = "+" + pointsPerFood + " Food: " + food;
                  ...
              }
              
              //Check if the tag of the trigger collided with is Soda.
              else if(other.tag == "Soda")
              {
                  ...
                  foodText.text = "+" + pointsPerSoda + " Food: " + food;
                  ...
              }
          }

          public void LoseFood (int loss)
          {
              ...
              foodText.text = "-"+ loss + " Food: " + food;
              ...
          }

+ 논의할 만한 것들
    + Food Text 갱신을 OnTriggerEnter2D에서 바로 하는 이슈
        + UI 코드에서 Player 정보를 가져와서 표시하는 것이 나을 수 있다.

### 2. Audio and Sound Manager

+ Sound Manager 추가
    + Singleton으로 설정
    + Sound Source 2개 
        + BGM, Effect
    + BGM은 시작시, Loop 플레이
    + Effect는 밖에서 호출
        + `public void PlaySingle(AudioClip clip)`
        + `public void RandomizeSfx (params AudioClip[] clips)`

    + Code

          using UnityEngine;
          using System.Collections;

          public class SoundManager : MonoBehaviour 
          {
              public AudioSource efxSource;                   //Drag a reference to the audio source which will play the sound effects.
              public AudioSource musicSource;                 //Drag a reference to the audio source which will play the music.
              public static SoundManager instance = null;     //Allows other scripts to call functions from SoundManager.             
              public float lowPitchRange = .95f;              //The lowest a sound effect will be randomly pitched.
              public float highPitchRange = 1.05f;            //The highest a sound effect will be randomly pitched.
              
              void Awake ()
              {
                  if (instance == null)
                      instance = this;
                  else if (instance != this)
                      Destroy (gameObject);
                  DontDestroyOnLoad (gameObject);
              }
              
              public void PlaySingle(AudioClip clip)
              {
                  efxSource.clip = clip;
                  efxSource.Play ();
              }
              
              public void RandomizeSfx (params AudioClip[] clips)
              {
                  int randomIndex = Random.Range(0, clips.Length);
                  float randomPitch = Random.Range(lowPitchRange, highPitchRange);
                  efxSource.pitch = randomPitch;
                  efxSource.clip = clips[randomIndex];
                  efxSource.Play();
              }
          }    

+ Effect 추가
    + Player

          public AudioClip moveSound1;				//1 of 2 Audio clips to play when player moves.
          public AudioClip moveSound2;				//2 of 2 Audio clips to play when player moves.
          public AudioClip eatSound1;					//1 of 2 Audio clips to play when player collects a food object.
          public AudioClip eatSound2;					//2 of 2 Audio clips to play when player collects a food object.
          public AudioClip drinkSound1;				//1 of 2 Audio clips to play when player collects a soda object.
          public AudioClip drinkSound2;				//2 of 2 Audio clips to play when player collects a soda object.
          public AudioClip gameOverSound;				//Audio clip to play when player dies.

    + Enemy

          public AudioClip attackSound1;						//First of two audio clips to play when attacking the player.
          public AudioClip attackSound2;						//Second of two audio clips to play when attacking the player.

    + Wall

          public AudioClip chopSound1;				//1 of 2 audio clips that play when the wall is attacked by the player.
          public AudioClip chopSound2;				//2 of 2 audio clips that play when the wall is attacked by the player.


+ Effect 플레이 호출
    + Player

          protected override void AttemptMove <T> (int xDir, int yDir)
          {
            ...
            if (Move (xDir, yDir, out hit)) 
            {
              SoundManager.instance.RandomizeSfx (moveSound1, moveSound2);
            }
            ...
          }

          private void OnTriggerEnter2D (Collider2D other)
          {
            ...
            else if(other.tag == "Food")
            {
              ...
              SoundManager.instance.RandomizeSfx (eatSound1, eatSound2);
              ...
            }
            
            //Check if the tag of the trigger collided with is Soda.
            else if(other.tag == "Soda")
            {
              ...
              SoundManager.instance.RandomizeSfx (drinkSound1, drinkSound2);
              ...
            }
          }

          private void CheckIfGameOver ()
          {
            //Check if food point total is less than or equal to zero.
            if (food <= 0) 
            {
              ...
              SoundManager.instance.PlaySingle (gameOverSound);
              SoundManager.instance.musicSource.Stop();
              ...
            }
          }

    + Enemy

          protected override void OnCantMove <T> (T component)
          {
            ...
            SoundManager.instance.RandomizeSfx (attackSound1, attackSound2);
          }

    + Wall

          public void DamageWall (int loss)
          {
            SoundManager.instance.RandomizeSfx (chopSound1, chopSound2);
            ...
          }

+ 논의할 만한 것들
    + Player, Enemy, Wall의 Effect Asset을 List로 지정하는 것이 낫지 않을까?
        + `SoundManager.instance.RandomizeSfx(soundList.ToArray());`
    + 3D 게임의 경우 AudioSource가 실제 소리를 내는 Object에 달려 있어야 3D 사운드가 난다.

### 3. Adding Mobile Controls

+ Player에 field 추가

      private Vector2 touchOrigin = -Vector2.one; //Used to store location of screen touch origin for mobile controls.

+ 터치점을 가져와서 터치 방향을 확인
    + 상하, 좌우 여부 결정
+ Player에 코드 추가

      private void Update ()
      {
        ...
      #if UNITY_STANDALONE || UNITY_WEBPLAYER
        ...
      #elif UNITY_IOS || UNITY_ANDROID || UNITY_WP8 || UNITY_IPHONE
        if (Input.touchCount > 0)
        {
          Touch myTouch = Input.touches[0];
          if (myTouch.phase == TouchPhase.Began)
          {
            touchOrigin = myTouch.position;
          }
          else if (myTouch.phase == TouchPhase.Ended && touchOrigin.x >= 0)
          {
            Vector2 touchEnd = myTouch.position;
            float x = touchEnd.x - touchOrigin.x;
            float y = touchEnd.y - touchOrigin.y;
            touchOrigin.x = -1;
            if (Mathf.Abs(x) > Mathf.Abs(y))
              horizontal = x > 0 ? 1 : -1;
            else
              vertical = y > 0 ? 1 : -1;
          }
        }
      #endif //End of mobile platform dependendent compilation section started above with #elif
        ...
      }

+ 논의할 만한 것들
    + touchOrigin을 nullable로 하는 것이 낫지 않을까?
        + https://docs.microsoft.com/ko-kr/dotnet/csharp/programming-guide/nullable-types/using-nullable-types
        + `private Vector2? touchOrigin = null;`
        + `if (... && touchOrigin.HasValue)`
        + `float x = touchEnd.x - touchOrigin.Value.x;` or `if (... && touchOrigin is Vector2 origin)`

