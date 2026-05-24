# Bitwarden Duplicate Cleaner CLI

## About

Tool to find and ultimately clean duplicates from a Bitwarden export file. Bitwarden's JSON format is the supported format, as it exports with much more data than the CSV export.

## Export Formats / Data Structures

The JSON object when exported looks like:

```{
	"encrypted": false,
		"folders": [
		{
		  "name": "*Main",
		  "id": "e47f96fa-0a2f-4907-b5d0-b4520137f76e"
		}
	],
	"items": [
		{
		  "passwordHistory": [],
		  "revisionDate": "2026-04-18T00:47:12.636Z",
		  "creationDate": "2024-01-28T05:28:03.233Z",
		  "id": "cc4a7b58-4ef7-467d-8ebc-b105005a1a4b",
		  "folderId": "e47f96fa-0a2f-4907-b5d0-b4520137f76e",
		  "type": 1,
		  "reprompt": 0,
		  "name": "Google",
		  "notes": null,
		  "favorite": false,
		  "fields": [],
		  "login": {
			"uris": [
			  {
				"uri": "https://domain.com"
			  }
			],
			"fido2Credentials": [],
			"username": "example@email.com",
			"password": "password",
			"totp": null
		  },
		  "collectionIds": null
		}
	]
}
```

The `items.type` values represent one of:

- 1 - Regular Username/Password/Passkey entry
- 3 - Debit/Credit Card