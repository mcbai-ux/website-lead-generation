# Website Lead Generation Kit

Complete lead generation system for microbiocol.com with email-gated tools, Mailchimp integration, and automated welcome emails.

## Contents

| File | Purpose |
|------|---------|
| `free-business-tools-page.html` | Landing page with email gate for 4 business tools |
| `free-creator-tools-page.html` | Landing page with email gate for 5 creator tools |
| `homepage-newsletter-widget.html` | Newsletter signup widget for homepage |
| `welcome-email-template.html` | Mailchimp welcome email template |
| `Lead Generation Setup Guide.docx` | Complete setup instructions |

## How It Works

1. Visitor lands on tools page
2. Email gate popup asks for email before tool access
3. Email submitted to Mailchimp via JSONP (no page redirect)
4. localStorage remembers returning visitors
5. Mailchimp automation sends welcome email with all tool links
6. Tools open in fullscreen iframe modals

## Setup

See `Lead Generation Setup Guide.docx` for detailed step-by-step instructions.

## Integration

- **Email Provider:** Mailchimp (JSONP integration)
- **CMS:** WordPress (Custom HTML blocks)
- **Tools:** Hosted as static HTML on GitHub Pages or WordPress

## License

MIT License - Microbiocol AI

## Author

Built by [Microbiocol AI](https://microbiocol.com)
