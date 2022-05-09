# 動作の実行

大体この通り、あとはissueに貼ってある問題を解決すると動く。
https://qiita.com/okubo999/items/6c8b001e79376f594ea3



# ORB_SLAM2　コードリーディング参考資料

- [20180527 ORB SLAM Code Reading](https://www.slideshare.net/takmin/20180527-orb-slam-code-reading)

- [ORB-SLAMの手法解説](https://www.slideshare.net/MasayaKaneko/orbslam-84842802)

- [SLAMチュートリアル大会資料(ORB-SLAM)](https://www.slideshare.net/MasayaKaneko/slamorbslam)
    - p18 概念図
    - p20 Covisibility Graph
    - p36 ORB-SLAMの立ち位置

# 特徴点の学習
三次元幾何の知識はあるが特徴点の知識が足りていない

- [4-6 画像処理](http://www.mi.u-tokyo.ac.jp/consortium2/pdf/4-6_literacy_level_note.pdf)

- [OpenCV: 特徴点抽出とマッチング](https://ohke.hateblo.jp/entry/2019/08/03/235500)


- [OpenCV公式チュートリアル](http://labs.eecs.tottori-u.ac.jp/sd/Member/oyamada/OpenCV/html/index.html)

  - [目次](http://labs.eecs.tottori-u.ac.jp/sd/Member/oyamada/OpenCV/html/py_tutorials/py_tutorials.html)
  - [特徴点のマッチング](http://labs.eecs.tottori-u.ac.jp/sd/Member/oyamada/OpenCV/html/py_tutorials/py_feature2d/py_matcher/py_matcher.html)
  - [特徴量検出と特徴量記述](http://labs.eecs.tottori-u.ac.jp/sd/Member/oyamada/OpenCV/html/py_tutorials/py_feature2d/py_table_of_contents_feature2d/py_table_of_contents_feature2d.html#py-table-of-content-feature2d)
    - Harris
    - Shi-Tomasi
    - SHIFT
    - KAZE
    - AKAZE
    - ORB
  - [SIFT (Scale-Invariant Feature Transform)の導入](http://labs.eecs.tottori-u.ac.jp/sd/Member/oyamada/OpenCV/html/py_tutorials/py_feature2d/py_sift_intro/py_sift_intro.html)
  - [局所勾配特徴抽出技術](https://www.jstage.jst.go.jp/article/jjspe/77/12/77_1109/_pdf)

# 依存ライブラリ(？)
  - opencv2
  - mutex
  - ()

# アーキテクチャ

GithubWikiでうまくUMLが書けないので、あとにする。

# Tracking層の読み込み

Frame --> Extract ORB --> Initial Pose Estimation from last frame or Relocalisation --> Track Local Map

- Files
  - Frame.h
    - Frame.cc
  - Tracking.h
    - Tracking.cc
  -type
    - ORBextractor.h
      - ORBextractor.cc
    - ORBVocabulary
      

- Frame
  - Frame() 
    - ステレオカメラ、RGB-Dカメラ、Monocularカメラ、に対応するフレームのコンストラクタがある
    - コンストラクタでは、入力画像に対して、ExtractORBを行い、cv::KeyPoint型のmvKeysがあれば、UndistortKeyPointsする、なければ終了、　その後、ComputeStereoMatchesし、もし初回起動であれば、ComputeImageBoundsし、最後に、AssignFeaturesToGridする。
  - void ExtractORB(int flag, const cv::Mat &im)
    - 
  - void ComputeBoW()
  - void SetPose(cv::Mat Tcw)
  - void UpdatePoseMatrices()
  - bool isInFrustum(MapPoint* pMP, float viewingCosLimit)
  - bool PosInGrid(const cv::KeyPoint &kp, int &posX, int &posY)
  - vector<size_t> GetFeaturesInArea(const float &x, const float  &y, const float  &r, const int minLevel=-1, const int maxLevel=-1) const
  - void ComputeStereoMatches()
  - void ComputeStereoFromRGBD(const cv::Mat &imDepth)
  - cv::Mat UnprojectStereo(const int &i)
  
- Extract ORB
- Initial Pose Estimation from last frame or Relocalisation
- Track Local Map

# Local Mapping 層の読み込み

# Loop Closing 層の読み込み