🗺️ 스터디 상세정보 구글 맵 설정
1단계: Maps_flutter 패키지 추가
pubspec.yaml 파일의 dependencies: 섹션에 아래 라인을 추가합니다.

YAML

dependencies:
  google_maps_flutter: ^2.6.1
터미널에서 flutter pub get 명령어를 실행합니다.

2단계: Google Maps API 키 발급 및 설정
[Google Cloud Console](https://console.cloud.google.com/)에서 **"Maps SDK for Android"**와 **"Maps SDK for iOS"**를 활성화하고 API 키를 발급받습니다.

Android 설정: android/app/src/main/AndroidManifest.xml 파일의 <application> 태그 안에 아래 코드를 추가하고 YOUR_API_KEY를 교체합니다.

XML

<meta-data android:name="com.google.android.geo.API_KEY"
           android:value="YOUR_API_KEY"/>
iOS 설정: ios/Runner/AppDelegate.swift 파일에 아래 코드를 추가하고 YOUR_API_KEY를 교체합니다.

Swift

import GoogleMaps

GMSServices.provideAPIKey("YOUR_API_KEY")
3단계: study_detail_page.dart 코드 수정
lib/models/3_category/study_detail_page.dart 파일의 내용을 아래 코드로 교체합니다.

<details>
<summary><b>👨‍💻 study_detail_page.dart 전체 코드 보기 (클릭하여 펼치기)</b></summary>

Dart

import 'package:flutter/material.dart';
 import 'package:intl/intl.dart';
 import 'package:cloud_firestore/cloud_firestore.dart';
 import 'package:firebase_auth/firebase_auth.dart';
 import 'package:google_maps_flutter/google_maps_flutter.dart';
 import 'package:geocoding/geocoding.dart';

class StudyDetailPage extends StatefulWidget {
  final String studyId;
  final Map<String, dynamic> studyData;
  const StudyDetailPage({super.key, required this.studyId, required this.studyData});

  @override
  State<StudyDetailPage> createState() => _StudyDetailPageState();
}

class _StudyDetailPageState extends State<StudyDetailPage> {
  GoogleMapController? _mapController;
  final Set<Marker> _markers = {};
  LatLng? _studyLocation;

  @override
  void initState() {
    super.initState();
    if (widget.studyData['type'] == '오프라인') {
      _loadMapData();
    }
  }

  Future<void> _loadMapData() async {
    String locationString = widget.studyData['location'] ?? '';
    if (locationString.isEmpty) return;

    try {
      List<Location> locations = await locationFromAddress(locationString);
      if (locations.isNotEmpty) {
        final location = locations.first;
        setState(() {
          _studyLocation = LatLng(location.latitude, location.longitude);
          final marker = Marker(
            markerId: MarkerId(widget.studyId),
            position: _studyLocation!,
            infoWindow: InfoWindow(title: widget.studyData['title']),
          );
          _markers.add(marker);
        });
      }
    } catch (e) {
      print("좌표 변환 실패: $e");
    }
  }
  
  // ... (기타 함수 생략) ...

  @override
  Widget build(BuildContext context) {
    // ... (변수 선언 생략) ...
    return Scaffold(
      appBar: AppBar(
        // ...
      ),
      body: SingleChildScrollView(
        child: Column(
            children: [
              // ... (기존 UI 위젯들) ...
              
              if (widget.studyData['type'] == '오프라인' && _studyLocation != null) ...[
                const SizedBox(height: 32),
                Text('📍 스터디 장소'),
                const SizedBox(height: 16),
                SizedBox(
                  height: 250,
                  child: ClipRRect(
                    borderRadius: BorderRadius.circular(12),
                    child: GoogleMap(
                      initialCameraPosition: CameraPosition(
                        target: _studyLocation!,
                        zoom: 15,
                      ),
                      markers: _markers,
                      onMapCreated: (controller) {
                        _mapController = controller;
                      },
                    ),
                  ),
                ),
              ],
              
              // ... (기존 UI 위젯들) ...
            ],
          ),
      ),
    );
  }
}
</details>

🤖 AI 회의록 요약 기능 설정 (Python)
1단계: 사전 준비
Firebase 프로젝트 생성 및 Blaze 요금제 업그레이드

Firestore 데이터베이스 생성

Gemini API 키 발급: [Google AI Studio](https://aistudio.google.com/app/apikey)에서 API 키를 발급받습니다.

2단계: Firebase Functions 환경 설정
기존 설정 삭제: 프로젝트 루트에 functions, firebase.json, .firebaserc가 있다면 모두 삭제합니다.

프로젝트 초기화: 프로젝트 루트에서 터미널을 열고 아래 명령어를 실행합니다.

Bash

firebase init functions
설정 진행: Use an existing project → 새 Firebase 프로젝트 선택 → Python → Y 순서로 선택합니다.

3단계: Python 코드 및 라이브러리 설정
functions/requirements.txt 파일 수정:

Plaintext

firebase-functions==0.2.0
firebase-admin==6.5.0
google-generativeai==0.5.0
functions/main.py 파일 수정:

<details>
<summary><b>🐍 main.py 전체 코드 보기 (클릭하여 펼치기)</b></summary>

Python

import os
from firebase_admin import initialize_app, firestore
from firebase_functions import https_fn
import google.generativeai as genai

initialize_app()

gemini_api_key = os.environ.get("GEMINI_KEY")
if gemini_api_key:
    genai.configure(api_key=gemini_api_key)
else:
    print("경고: GEMINI_KEY 환경 변수가 설정되지 않았습니다.")

@https_fn.on_call(region="asia-northeast3")
def summarizeChat(req: https_fn.CallableRequest) -> https_fn.Response:
    """스터디 채팅 내용을 요약하여 회의록을 생성합니다."""

    if not gemini_api_key:
        raise https_fn.HttpsError(code=https_fn.FunctionsErrorCode.INTERNAL, message="Gemini API 키가 서버에 설정되지 않았습니다.")
    if req.auth is None:
        raise https_fn.HttpsError(code=https_fn.FunctionsErrorCode.UNAUTHENTICATED, message="인증된 사용자만 이 기능을 사용할 수 있습니다.")

    study_group_id = req.data.get("studyGroupId")
    if not study_group_id:
        raise https_fn.HttpsError(code=https_fn.FunctionsErrorCode.INVALID_ARGUMENT, message="스터디 그룹 ID가 필요합니다.")

    db = firestore.client()
    messages_ref = db.collection("chats").document(study_group_id).collection("messages").order_by("timestamp").stream()

    chat_history = ""
    for msg in messages_ref:
        msg_data = msg.to_dict()
        sender = msg_data.get("senderNickname", "익명")
        message = msg_data.get("message", "")
        chat_history += f"[{sender}]: {message}\n"

    if not chat_history.strip():
        return "요약할 채팅 내용이 없습니다."

    model = genai.GenerativeModel('gemini-pro')
    prompt = f"""
        다음은 스터디 그룹의 채팅 대화 내용이야. 이 대화 내용을 바탕으로 아래 형식에 맞춰 회의록을 생성해 줘.

        [대화 내용]
        {chat_history}

        [회의록 형식]
        ### 회의 주제
        - 이 대화의 핵심 주제를 한 문장으로 요약해 줘.
        ### 주요 논의 내용
        - 논의된 주요 내용을 항목별로 정리해 줘.
        ### 결정 사항
        - 명확하게 결정된 내용들을 정리해 줘.
        ### 할 일 (Action Items)
        - 특정 사용자에게 할당된 작업이나 다음 스터디까지 해야 할 일을 "@사용자" 형식으로 명시해서 정리해 줘.
    """

    try:
        response = model.generate_content(prompt)
        return response.text
    except Exception as e:
        print(f"Gemini API 호출 중 오류 발생: {e}")
        raise https_fn.HttpsError(code=https_fn.FunctionsErrorCode.INTERNAL, message="AI 모델을 호출하는 중 오류가 발생했습니다.")
</details>

라이브러리 수동 설치:

Bash

# 1. functions 폴더로 이동
cd functions
# 2. 가상 환경 활성화
source venv/Scripts/activate
# 3. 라이브러리 설치
pip install -r requirements.txt
# 4. 프로젝트 루트로 복귀
cd ..
4단계: API 키 설정 및 최종 배포
API 키 설정: 프로젝트 루트에서 아래 명령어를 실행합니다. (YOUR_GEMINI_API_KEY는 실제 키로 교체)

Bash

firebase functions:config:set gemini.key="YOUR_GEMINI_API_KEY"
배포:

Bash

firebase deploy --only functions