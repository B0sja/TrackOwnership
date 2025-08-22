# TrackOwnership

A decentralized music rights and royalty management system on Stacks blockchain. This smart contract enables producers to register music tracks with comprehensive ownership and royalty distribution management.

## Features

- **Music Rights NFTs**: Register tracks as non-fungible tokens
- **Producer Network**: Verified producer registration system
- **Royalty Splits**: Configurable percentage-based royalty distribution
- **Track Credits**: Comprehensive contributor and role tracking
- **Rights Transfers**: Secure ownership transfers between parties

## Smart Contract Functions

### Administrative
- `set-contract-owner`: Update contract owner
- `register-producer`: Register as verified producer
- `deactivate-producer`: Deactivate producer status

### Track Management
- `register-track`: Create new track rights NFT
- `transfer-track-rights`: Transfer ownership to new holder
- `set-royalty-split`: Configure royalty distribution
- `set-track-credits`: Update track contributor information

### Query Functions
- `get-track-info`: Retrieve track metadata
- `get-track-credits`: View contributor information
- `get-royalty-split`: Check royalty distribution
- `get-producer-info`: View producer details

## Getting Started

1. Deploy contract to Stacks testnet/mainnet
2. Register as a producer with your studio name
3. Register tracks with complete metadata
4. Configure royalty splits for distributors
5. Manage rights transfers and credits

## Use Cases

- Independent music labels
- Artist collective management
- Streaming platform integration
- Music licensing platforms

## License

MIT License
\`\`\`

```clarity file="project-3-certificates/contracts/credential-system.clar"
;; CredentialSystem - A digital certification and academic credential verification platform
;; This contract allows institutions to issue verifiable digital certificates and diplomas

(define-non-fungible-token academic-credential uint)

;; Data storage
(define-map credential-details uint {program-name: (string-ascii 64), recipient-name: (string-ascii 256), certificate-uri: (string-utf8 256)})
(define-map credential-achievements uint (list 20 {skill: (string-ascii 32), level: (string-ascii 64)}))
(define-map institution-registry principal {institution-name: (string-ascii 64), accredited: bool})
(define-map verification-records {verifier-id: principal, credential-id: uint} {verified: bool, verification-score: uint})
(define-map credential-recipients uint principal)

;; Error codes
(define-constant ERR_UNAUTHORIZED (err u100))
(define-constant ERR_INSTITUTION_NOT_ACCREDITED (err u101))
(define-constant ERR_CREDENTIAL_NOT_EXISTS (err u102))
(define-constant ERR_ALREADY_ISSUED (err u103))
(define-constant ERR_INVALID_DATA (err u104))
(define-constant ERR_NOT_RECIPIENT (err u105))
(define-constant ERR_INVALID_PRINCIPAL (err u106))
(define-constant ERR_EMPTY_FIELD (err u107))
(define-constant ERR_INVALID_SCORE (err u108))

;; Constants
(define-constant NULL_PRINCIPAL 'SP000000000000000000002Q6VF78)
(define-constant MAX_VERIFICATION_SCORE u100)

;; Contract administrator
(define-data-var contract-admin principal tx-sender)

;; Admin functions
(define-public (update-admin (new-admin principal))
  (begin
    (asserts! (is-eq tx-sender (var-get contract-admin)) ERR_UNAUTHORIZED)
    (asserts! (not (is-eq new-admin NULL_PRINCIPAL)) ERR_INVALID_PRINCIPAL)
    (ok (var-set contract-admin new-admin))))

;; Institution management
(define-public (register-institution (institution-name (string-ascii 64)))
  (begin
    (asserts! (> (len institution-name) u0) ERR_EMPTY_FIELD)
    (let ((institution-status (default-to {institution-name: "", accredited: false} (map-get? institution-registry tx-sender))))
      (asserts! (not (get accredited institution-status)) ERR_ALREADY_ISSUED)
      (ok (map-set institution-registry tx-sender {institution-name: institution-name, accredited: true})))))

(define-public (revoke-accreditation)
  (let ((institution-status (default-to {institution-name: "", accredited: false} (map-get? institution-registry tx-sender))))
    (asserts! (get accredited institution-status) ERR_INSTITUTION_NOT_ACCREDITED)
    (ok (map-set institution-registry tx-sender 
      {institution-name: (get institution-name institution-status), accredited: false}))))

;; Credential issuance
(define-public (issue-credential 
    (recipient principal) 
    (credential-id uint) 
    (program-name (string-ascii 64)) 
    (recipient-name (string-ascii 256)) 
    (certificate-uri (string-utf8 256)))
  (begin
    (asserts! (or (is-eq tx-sender (var-get contract-admin)) 
                 (is-some (map-get? institution-registry tx-sender))) ERR_UNAUTHORIZED)
    (asserts! (is-none (nft-get-owner? academic-credential credential-id)) ERR_ALREADY_ISSUED)
    
    (asserts! (not (is-eq recipient NULL_PRINCIPAL)) ERR_INVALID_PRINCIPAL)
    (asserts! (> (len program-name) u0) ERR_EMPTY_FIELD)
    (asserts! (> (len recipient-name) u0) ERR_EMPTY_FIELD)
    (asserts! (> (len certificate-uri) u0) ERR_EMPTY_FIELD)
    
    (try! (nft-mint? academic-credential credential-id recipient))
    (map-set credential-details credential-id {program-name: program-name, recipient-name: recipient-name, certificate-uri: certificate-uri})
    (map-set credential-recipients credential-id recipient)
    (ok credential-id)))

(define-public (transfer-credential (credential-id uint) (new-recipient principal))
  (begin
    (asserts! (is-eq tx-sender (unwrap! (nft-get-owner? academic-credential credential-id) ERR_CREDENTIAL_NOT_EXISTS)) ERR_NOT_RECIPIENT)
    (asserts! (not (is-eq new-recipient NULL_PRINCIPAL)) ERR_INVALID_PRINCIPAL)
    (try! (nft-transfer? academic-credential credential-id tx-sender new-recipient))
    (map-set credential-recipients credential-id new-recipient)
    (ok true)))

;; Verification system
(define-public (verify-credential (credential-id uint) (verification-score uint) (verified bool))
  (begin
    (asserts! (is-some (map-get? institution-registry tx-sender)) ERR_INSTITUTION_NOT_ACCREDITED)
    (asserts! (is-some (nft-get-owner? academic-credential credential-id)) ERR_CREDENTIAL_NOT_EXISTS)
    (asserts! (<= verification-score MAX_VERIFICATION_SCORE) ERR_INVALID_SCORE)
    (ok (map-set verification-records {verifier-id: tx-sender, credential-id: credential-id} 
                {verified: verified, verification-score: verification-score}))))

;; Helper functions
(define-private (validate-achievement (achievement {skill: (string-ascii 32), level: (string-ascii 64)}))
  (and (> (len (get skill achievement)) u0) (> (len (get level achievement)) u0)))

(define-private (validate-achievements (achievements (list 20 {skill: (string-ascii 32), level: (string-ascii 64)})))
  (let ((achievements-len (len achievements)))
    (and 
      (> achievements-len u0)
      (is-eq achievements-len (len (filter validate-achievement achievements))))))

;; Achievement management
(define-public (set-credential-achievements (credential-id uint) (achievements (list 20 {skill: (string-ascii 32), level: (string-ascii 64)})))
  (begin
    (asserts! (is-eq tx-sender (var-get contract-admin)) ERR_UNAUTHORIZED)
    (asserts! (is-some (nft-get-owner? academic-credential credential-id)) ERR_CREDENTIAL_NOT_EXISTS)
    (asserts! (validate-achievements achievements) ERR_INVALID_SCORE)
    (ok (map-set credential-achievements credential-id achievements))))

;; Read-only functions
(define-read-only (get-credential-details (credential-id uint))
  (map-get? credential-details credential-id))

(define-read-only (get-credential-achievements (credential-id uint))
  (map-get? credential-achievements credential-id))

(define-read-only (get-verification-record (verifier-id principal) (credential-id uint))
  (map-get? verification-records {verifier-id: verifier-id, credential-id: credential-id}))

(define-read-only (get-institution-info (institution-id principal))
  (map-get? institution-registry institution-id))

(define-read-only (get-credential-owner (credential-id uint))
  (nft-get-owner? academic-credential credential-id))

(define-read-only (is-institution-accredited (institution-id principal))
  (match (map-get? institution-registry institution-id)
    institution-data (get accredited institution-data)
    false))
