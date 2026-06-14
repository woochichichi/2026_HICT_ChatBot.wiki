> ⚠️ **이 페이지는 초기 PDF 계획 기준입니다.** 현재는 위키(Confluence) HTML 수집 + 로컬 bge-m3 임베딩 + Hybrid 검색으로 발전했습니다 → [현재 시스템 구조](현재-시스템-구조) 참조.

<html>
<body>
<!--StartFragment--><html><head></head><body><blockquote><p>“PDF 업무편람을 AI가 잘 검색하고 답변할 수 있게, 잘게 정리해서 벡터DB에 넣는 과정”</p></blockquote><p>단계를 순서대로 풀면:</p><hr><h1>1. 원본 PDF 준비</h1><pre><code class="language-text">data/raw/manual.pdf
</code></pre><p>여기에 업무편람 PDF가 들어있음.</p><p>예:</p><ul><li><p>증권 업무편람</p></li><li><p>상담 매뉴얼</p></li><li><p>FAQ 문서</p></li></ul><hr><h1>2. PDF 분석(parse)</h1><pre><code class="language-text">scripts/parse_pdf.py
</code></pre><p>이 스크립트가 PDF를 읽음.</p><p>내부적으로:</p><pre><code class="language-text">services/parsers/docling_pdf.parse_pdf
</code></pre><p>를 호출함.</p><hr><h1>3. Docling이 PDF를 구조적으로 해석</h1><p>여기가 핵심임.</p><p>단순히 글자만 읽는 게 아니라:</p><pre><code class="language-text">제목
문단
표
표 행
</code></pre><p>같은 구조를 분석함.</p><p>예:</p><pre><code class="language-text">1. 계좌 개설
  - 비대면 계좌 개설 가능
</code></pre><p>를:</p><pre><code class="language-python">heading
paragraph
</code></pre><p>형태로 구분함.</p><hr><h1>4. 제목 깊이(heading level) 추정</h1><pre><code class="language-text">1. 대분류
1.1 중분류
- 소항목
</code></pre><p>이런 한국어 개조식 패턴을 보고:</p><pre><code class="language-python">heading_level = 1
heading_level = 2
</code></pre><p>처럼 계층 구조를 추정함.</p><p>즉:</p><pre><code class="language-text">계좌
 └ 고객관리
    └ 비대면개설
</code></pre><p>같은 트리 구조를 만드는 것.</p><hr><h1>5. hierarchy_path 부착</h1><p>각 문단에:</p><pre><code class="language-text">["계좌", "고객관리", "비대면개설"]
</code></pre><p>같은 경로를 붙임.</p><p>즉 AI가:</p><blockquote><p>"이 문장은 어떤 문맥 아래 있었는가?"</p></blockquote><p>를 알 수 있게 함.</p><p>RAG에서 엄청 중요함.</p><hr><h1>6. 표(table) 처리</h1><p>표는 AI가 잘 못 읽는 경우가 많아서 특별 처리함.</p><p>예를 들어:</p>
상태 | 의미
-- | --
A | 정상
B | 해지

<p>를:</p><pre><code class="language-markdown">| 상태 | 의미 |
| A | 정상 |
| B | 해지 |
</code></pre><p>형태로 변환하고,</p><p>행 단위로도 따로 저장함.</p><p>예:</p><pre><code class="language-text">상태=A, 의미=정상
</code></pre><p>이렇게 하면 검색 정확도가 좋아짐.</p><hr><h1>7. JSON 저장</h1><p>최종적으로:</p><pre><code class="language-text">data/processed/{doc_id}/docling.json
</code></pre><p>에 저장됨.</p><p>즉:</p><blockquote><p>“PDF를 AI 친화적인 구조 데이터로 변환한 결과물”</p></blockquote><p>임.</p><hr><h1>8. 이제 진짜 RAG 적재 시작</h1><pre><code class="language-text">scripts/ingest_manual.py
</code></pre><p>가 실행됨.</p><p>이 단계는:</p><blockquote><p>“AI 검색용으로 청크 나누고 임베딩해서 DB 저장”</p></blockquote><p>하는 과정.</p><hr><h1>9. chunk_blocks()</h1><p>문서를 잘게 자름.</p><p>왜냐면 LLM은 긴 문서를 통째로 검색하지 못하니까.</p><hr><h2>9-1. heading/table/faq 등</h2><pre><code class="language-text">1블록 = 1청크
</code></pre><p>예:</p><pre><code class="language-text">[FAQ]
Q. 계좌 해지는?
A. 영업점 방문
</code></pre><p>이런 건 의미 단위가 명확해서 그대로 하나로 저장.</p><hr><h2>9-2. paragraph</h2><p>일반 문단은 너무 길 수도 있어서 합침.</p><p>조건:</p><pre><code class="language-text">같은 hierarchy_path 안에서
150~400 tokens
</code></pre><p>정도로 묶음.</p><p>즉:</p><pre><code class="language-text">계좌 &gt; 고객관리
</code></pre><p>아래 문단들끼리만 합침.</p><p>문맥 유지 목적.</p><hr><h2>overlap</h2><pre><code class="language-text">12% overlap
</code></pre><p>은:</p><p>앞 청크 일부를 다음 청크에도 살짝 포함시키는 것.</p><p>왜냐면 문장이 청크 경계에서 끊기면 검색 품질이 떨어지기 때문.</p><p>예:</p><pre><code class="language-text">청크1:
...계좌 개설 시

청크2:
계좌 개설 시 필요한 서류는...
</code></pre><p>이렇게 일부 중복시킴.</p><hr><h1>10. 임베딩(Embedding)</h1><p>이제 AI용 숫자 벡터로 변환.</p><pre><code class="language-text">embed(titles)
embed(contents)
</code></pre><p>Gemini embedding 모델 사용.</p><p>즉:</p><pre><code class="language-text">"계좌 개설"
</code></pre><p>→</p><pre><code class="language-text">[0.132, -0.882, ...]
</code></pre><p>같은 숫자 배열로 변환.</p><p>AI 검색은 결국:</p><blockquote><p>“의미가 비슷한 벡터 찾기”</p></blockquote><p>임.</p><hr><h1>11. Vector DB 저장(upsert)</h1><p>최종적으로:</p><pre><code class="language-text">faq_titles
faq_contents
</code></pre><p>컬렉션에 저장.</p><p>저장되는 건:</p><ul><li><p>chunk 내용</p></li><li><p>embedding</p></li><li><p>metadata</p></li><li><p>hierarchy_path</p></li><li><p>source page</p></li></ul><p>등.</p><hr><h1>최종 결과</h1><p>이제 사용자가:</p><blockquote><p>“비대면 계좌 개설 어떻게 해?”</p></blockquote><p>라고 물으면:</p><ol><li><p>질문도 embedding</p></li><li><p>vector DB에서 유사 chunk 검색</p></li><li><p>관련 업무편람 chunk 가져옴</p></li><li><p>LLM이 답변 생성</p></li></ol><p>하는 구조가 됨.</p><p>즉 전체 흐름은:</p><pre><code class="language-text">PDF
→ 구조 분석
→ 계층화
→ 청크 분리
→ 임베딩
→ 벡터DB 저장
→ AI 검색 가능
</code></pre><p>이라고 이해하면 됨.</p></body></html><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><html><head></head><body><p>쉽게 말하면 이 흐름은:</p><blockquote><p>“PDF 업무편람을 AI가 잘 검색하고 답변할 수 있게, 잘게 정리해서 벡터DB에 넣는 과정”</p></blockquote><p>입니다.</p><p>단계를 순서대로 풀면:</p><hr><h1>1. 원본 PDF 준비</h1><pre><code class="language-text">data/raw/manual.pdf
</code></pre><p>여기에 업무편람 PDF가 들어있음.</p><p>예:</p><ul><li><p>증권 업무편람</p></li><li><p>상담 매뉴얼</p></li><li><p>FAQ 문서</p></li></ul><hr><h1>2. PDF 분석(parse)</h1><pre><code class="language-text">scripts/parse_pdf.py
</code></pre><p>이 스크립트가 PDF를 읽음.</p><p>내부적으로:</p><pre><code class="language-text">services/parsers/docling_pdf.parse_pdf
</code></pre><p>를 호출함.</p><hr><h1>3. Docling이 PDF를 구조적으로 해석</h1><p>여기가 핵심임.</p><p>단순히 글자만 읽는 게 아니라:</p><pre><code class="language-text">제목
문단
표
표 행
</code></pre><p>같은 구조를 분석함.</p><p>예:</p><pre><code class="language-text">1. 계좌 개설
  - 비대면 계좌 개설 가능
</code></pre><p>를:</p><pre><code class="language-python">heading
paragraph
</code></pre><p>형태로 구분함.</p><hr><h1>4. 제목 깊이(heading level) 추정</h1><pre><code class="language-text">1. 대분류
1.1 중분류
- 소항목
</code></pre><p>이런 한국어 개조식 패턴을 보고:</p><pre><code class="language-python">heading_level = 1
heading_level = 2
</code></pre><p>처럼 계층 구조를 추정함.</p><p>즉:</p><pre><code class="language-text">계좌
 └ 고객관리
    └ 비대면개설
</code></pre><p>같은 트리 구조를 만드는 것.</p><hr><h1>5. hierarchy_path 부착</h1><p>각 문단에:</p><pre><code class="language-text">["계좌", "고객관리", "비대면개설"]
</code></pre><p>같은 경로를 붙임.</p><p>즉 AI가:</p><blockquote><p>"이 문장은 어떤 문맥 아래 있었는가?"</p></blockquote><p>를 알 수 있게 함.</p><p>RAG에서 엄청 중요함.</p><hr><h1>6. 표(table) 처리</h1><p>표는 AI가 잘 못 읽는 경우가 많아서 특별 처리함.</p><p>예를 들어:</p>
상태 | 의미
-- | --
A | 정상
B | 해지

<p>를:</p><pre><code class="language-markdown">| 상태 | 의미 |
| A | 정상 |
| B | 해지 |
</code></pre><p>형태로 변환하고,</p><p>행 단위로도 따로 저장함.</p><p>예:</p><pre><code class="language-text">상태=A, 의미=정상
</code></pre><p>이렇게 하면 검색 정확도가 좋아짐.</p><hr><h1>7. JSON 저장</h1><p>최종적으로:</p><pre><code class="language-text">data/processed/{doc_id}/docling.json
</code></pre><p>에 저장됨.</p><p>즉:</p><blockquote><p>“PDF를 AI 친화적인 구조 데이터로 변환한 결과물”</p></blockquote><p>임.</p><hr><h1>8. 이제 진짜 RAG 적재 시작</h1><pre><code class="language-text">scripts/ingest_manual.py
</code></pre><p>가 실행됨.</p><p>이 단계는:</p><blockquote><p>“AI 검색용으로 청크 나누고 임베딩해서 DB 저장”</p></blockquote><p>하는 과정.</p><hr><h1>9. chunk_blocks()</h1><p>문서를 잘게 자름.</p><p>왜냐면 LLM은 긴 문서를 통째로 검색하지 못하니까.</p><hr><h2>9-1. heading/table/faq 등</h2><pre><code class="language-text">1블록 = 1청크
</code></pre><p>예:</p><pre><code class="language-text">[FAQ]
Q. 계좌 해지는?
A. 영업점 방문
</code></pre><p>이런 건 의미 단위가 명확해서 그대로 하나로 저장.</p><hr><h2>9-2. paragraph</h2><p>일반 문단은 너무 길 수도 있어서 합침.</p><p>조건:</p><pre><code class="language-text">같은 hierarchy_path 안에서
150~400 tokens
</code></pre><p>정도로 묶음.</p><p>즉:</p><pre><code class="language-text">계좌 &gt; 고객관리
</code></pre><p>아래 문단들끼리만 합침.</p><p>문맥 유지 목적.</p><hr><h2>overlap</h2><pre><code class="language-text">12% overlap
</code></pre><p>은:</p><p>앞 청크 일부를 다음 청크에도 살짝 포함시키는 것.</p><p>왜냐면 문장이 청크 경계에서 끊기면 검색 품질이 떨어지기 때문.</p><p>예:</p><pre><code class="language-text">청크1:
...계좌 개설 시

청크2:
계좌 개설 시 필요한 서류는...
</code></pre><p>이렇게 일부 중복시킴.</p><hr><h1>10. 임베딩(Embedding)</h1><p>이제 AI용 숫자 벡터로 변환.</p><pre><code class="language-text">embed(titles)
embed(contents)
</code></pre><p>Gemini embedding 모델 사용.</p><p>즉:</p><pre><code class="language-text">"계좌 개설"
</code></pre><p>→</p><pre><code class="language-text">[0.132, -0.882, ...]
</code></pre><p>같은 숫자 배열로 변환.</p><p>AI 검색은 결국:</p><blockquote><p>“의미가 비슷한 벡터 찾기”</p></blockquote><p>임.</p><hr><h1>11. Vector DB 저장(upsert)</h1><p>최종적으로:</p><pre><code class="language-text">faq_titles
faq_contents
</code></pre><p>컬렉션에 저장.</p><p>저장되는 건:</p><ul><li><p>chunk 내용</p></li><li><p>embedding</p></li><li><p>metadata</p></li><li><p>hierarchy_path</p></li><li><p>source page</p></li></ul><p>등.</p><hr><h1>최종 결과</h1><p>이제 사용자가:</p><blockquote><p>“비대면 계좌 개설 어떻게 해?”</p></blockquote><p>라고 물으면:</p><ol><li><p>질문도 embedding</p></li><li><p>vector DB에서 유사 chunk 검색</p></li><li><p>관련 업무편람 chunk 가져옴</p></li><li><p>LLM이 답변 생성</p></li></ol><p>하는 구조가 됨.</p><p>즉 전체 흐름은:</p><pre><code class="language-text">PDF
→ 구조 분석
→ 계층화
→ 청크 분리
→ 임베딩
→ 벡터DB 저장
→ AI 검색 가능
</code></pre><p>이라고 이해하면 됨.</p></body></html><!--EndFragment-->
</body>
</html>