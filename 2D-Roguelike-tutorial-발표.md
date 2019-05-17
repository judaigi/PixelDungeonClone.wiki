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
        - `            //While doingSetup is true the player can't move, prevent player from moving while title card is up.
            doingSetup = true;
            
            //Get a reference to our image LevelImage by finding it by name.
            levelImage = GameObject.Find("LevelImage");
            
            //Get a reference to our text LevelText's text component by finding it by name and calling GetComponent.
            levelText = GameObject.Find("LevelText").GetComponent<Text>();
            
            //Set the text of levelText to the string "Day" and append the current level number.
            levelText.text = "Day " + level;
            
            //Set levelImage to active blocking player's view of the game board during setup.
            levelImage.SetActive(true);
            
            //Call the HideLevelImage function with a delay in seconds of levelStartDelay.
            Invoke("HideLevelImage", levelStartDelay);`