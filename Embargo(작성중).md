# Embargo
### Embargo(엠바고)란?
엠바고는 메타데이터 또는 비트스트림에 대해 임시적으로 접근제한을 두는 것이다. 그것의 범위 또는 지속 시간은 다를 수 있지만 결국 다른 컨텐츠로부터 구별되어 사라진다는 것이다. 예를들어, 이것은 DSpace에서 라이센스 기반 또는 그 외에 IP기반의 요구사항 즉, 제도적으로 허용된 접근제한을 위한 컨텐츠로 영구적으로 두는 유용하지 않다. Restriction(제한)이란 기본적으로 관리되고 부여된 DSpace의 도구와 같은 것으로 문자적으로는 아이템, 컬렉션, 비트느스트림 등에 특별한 정책이다. Embargo(엠바고) 기능은 원래 DSPace 1.6의 일부로 소개 되었고, 아이템 안에 포함된 모든 비트스트림의 수준으로 가능했다. DSpace 3.0 에서 이 기능은 XML User Interface 로 확장되었고, 개별 비트스트림 단위까지 가능하게 되었다.

### DSpace 3.0 의 새 Embargo 기능
엠바고는 아이템 단위 그리고 비트스트림 단위를 지원하게 된다. 아이템 수준의 엠바고는 기본적으로 모든 비트스트림을 위한 것이긴 하지만 비트스트림 레벨에서 사용자정의 되어 진다.

DSpace 관리자는 아이템 제출 프로세스의 한 부분으로 Simple 또는 Advanced dialog 화면 중 선택할 수 있다. 이 것에 대한 자세한 설명은 [Simple Embargo Settings](https://wiki.duraspace.org/display/DSDOC5x/Embargo#Embargo-SimpleEmbargoSettings) and [Advanced Embargo Settings](https://wiki.duraspace.org/display/DSDOC5x/Embargo#Embargo-AdvancedEmbargoSettings) 에 나와있다.

이 설정은 [dspace.cfg](https://wiki.duraspace.org/display/DSDOC5x/Embargo#Embargo-dspace.cfg) 파일에 webui.submission.restrictstep.enableAdvancedForm 값으로 정의되어 있다. 만약 설정되어 있지 않다면 기본값은 Simple Embargo 이다.

> 설정 이름 변경됨.
  DSpace 4.0에서는 xmlui.submission.restrictstep.enableAdvancedForm 에서 webui.submission.restrictstep.enableAdvancedForm 으로 변경 되었다.

***
작성중입니다.(2016.10.17)