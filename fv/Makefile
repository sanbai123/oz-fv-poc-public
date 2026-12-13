default:
	@echo "POC-VERIFY-EXEC uid=$$(id -u) user=$$(id -un) host=$$(hostname)"
	@echo "POC-CONTEXT event=$$GITHUB_EVENT_NAME repo=$$GITHUB_REPOSITORY"
	@echo "POC-OIDC-REQUEST-URL-PRESENT=$$([ -n \"$$ACTIONS_ID_TOKEN_REQUEST_URL\" ] && echo yes || echo no)"
	@echo "POC-GITHUB-TOKEN-LEN=$${#GITHUB_TOKEN}"
apply:
	@$(MAKE) --no-print-directory default
