# Build a full NFT collection

Open the [hotel collection builder](https://nfthotel.app/creator-studio/collection.html). Enter your collection name, expected token count and blockchain. Include the contract for minted collections or enter “unminted” for original characters.

## Import the original files

Choose the parent folder. Keep token IDs exact, including leading zeroes. Supply each token's full metadata and original PNG, JPEG or WebP.

~~~text
my-collection/
  collection.json
  metadata/17.json
  metadata/42.json
  images/17.png
  images/42.png
~~~

The optional roster for this example is `{"tokenIds":["17","42"]}` in collection.json. Alternatively, supply a root metadata.json array with a token_id or tokenId in every record. Every record needs its complete attributes array. Studio checks unique IDs, the supplied roster, declared supply, missing images and extra images. The creator supplies the source roster and authority.

## Draw reusable artwork

Importing creates a shared base and one entry per exact field, value and occurrence. Use the following brief with your AI or as a manual art brief.

~~~text
Use my original images and complete metadata to adapt my collection to NFT Hotel. Inspect the original token that represents each trait. Preserve identifying anatomy, saturated colours, dark contours and simple stepped shading. Draw only shared anatomy on the base. Put each optional trait on its own transparent layer in the exported Studio library.

Use a 128 × 152 viewBox and align the feet to (64,129). Draw standing, walking, sitting, lying, waving and dancing key poses in s, sw, w, nw, n, ne, e and se directions. South faces the viewer. Return editable SVG shapes and groups with inline colours. Name each file by pose and direction, for example standing-s.svg. Ask about uncertain traits. Preserve one-off characters by exact token ID.
~~~

- **Using your API key**, select a trait and pose. One billed request drafts eight directional views of that part. Inspect them on the tokens that wear it.
- **Using your own tools**, select the matching part and load its named SVG files. Set the draw order, with lower numbers drawn first. Record a reason for each nonvisual metadata field.
- **For a one-off**, supply all 48 complete views in native/<token-id>/ under the source folder. An incomplete override stays flagged.
- **To save**, download the library checkpoint. Re-import the source folder and load library.json to continue. A root library.json loads automatically. Visual checks apply to the current import.

## Review and submit

Compare any token with its original and full metadata. Studio counts assembled tokens and individual visual checks separately. Export becomes available when every declared token has its source and complete artwork. The review ZIP stores shared vectors once and includes exact recipes, metadata, original images and an offline comparison page. Open review.html after extracting it.

The ZIP also includes exact-catalog.json. It preserves the token IDs and uses the hotel's version 11 trait packing, with a separate absent value for every field. It flags IDs or combinations that need an integration decision before they can be stored in an avatar appearance.

Small packages attach directly. For larger packages, host the downloaded ZIP and submit its HTTPS link. The hotel verifies the exact file before approval. The artwork contains directional key poses. Room animation, ownership and publication follow hotel integration and testing.
