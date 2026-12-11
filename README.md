# Visa-Free Travel Guide

정적 사이트 스냅샷입니다. 원본 Hugo 소스 저장소를 찾을 수 없어, 프로덕션(Cloudflare Pages `visafree-hugo-hugo`)에 배포된 정적 파일을 복원하고 SEO/GEO 패치를 적용한 결과물입니다.

- 사이트: https://visafree.techpawz.com/
- Cloudflare Pages 프로젝트: `visafree-hugo` (Production · main, Git 연동 없음)
- 적용 항목: JSON-LD(WebSite/Organization/Article/BreadcrumbList), `og:image` 폴백, meta description, `static/llms.txt`(`llms.txt`), `og-default.jpg`

## 배포

```bash
env -u CLOUDFLARE_API_TOKEN -u CLOUDFLARE_ACCOUNT_ID \
  npx wrangler pages deploy . --project-name=visafree-hugo --profile=hugh79757
```

## 참고

- 원본 Hugo 소스가 복원되면 이 스냅샷은 폐기하고 소스에 동일 패치를 적용합니다.
- 이 저장소에 대한 GitHub Actions 자동 빌드는 설정되어 있지 않습니다.
