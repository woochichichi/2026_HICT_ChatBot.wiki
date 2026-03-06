1단계(지금): MCP 없이 구현

```parse_pdf(input_path) -> ParsedDocument```

```save_parsed_document(...)```

```scripts/parse_pdf.py```

2단계(확장 필요 생기면): MCP 서버로 감싸기

```parse_pdf```

```list_documents```

```reindex_document```

```get_document_metadata```

이렇게 하면 지금은 빠르게 가고, 나중에 필요할 때 MCP tool로 감싸기만 하면 된다. MCP 자체가 tools/resources/prompts를 표준화하는 구조라, 내부 서비스 함수가 먼저 잘 나뉘어 있으면 뒤늦게 붙이기도 어렵지 않다.