## 4. Architecture and Polish 
### 1. Adding UI & Level Transitions

+ UI 요소 추가
    + 빈 Image 추가
        - 색깔을 Black으로 변경
        - 화면 전체 Stretch
    + Level 표시 Text 추가
        - 화면 Center에 Anchor 위치
        - Overflow 설정
    + Food 표시 Text 추가
        - 화면 Bottom에 Anchor 위치
        - Overflow 설정

+ UI 코드 추가
    + GameManager에 field 추가
        - `public float levelStartDelay = 2f;`
        - `private Text levelText;`
        - `private GameObject levelImage;`
    + GameManager에서 초기화 추가
    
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