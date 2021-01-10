### Background
* Since curse addons support lookup via fingerprint, we can match any addon to Curse regardless of it was installed via Ajour or not, and regardless of if it has the proper metadata in the .toc file referencing it's Curse id. This is because we can fingerprint the addon, and query that fingerprint against the Curse API.
* Tukui and WowInterface don't have this feature, so we have to rely on the .toc metadata to match it. Being that most addon authors are not good about adding that metadata, some addons are straight up impossible to match to these without some help. Therefore we highly recommend you install these addons via the `Catalog` because we then cache the info that lets us know how to match it back to this source.
* Github / Gitlab don't have any metadata to reference, so we cache what repository to match it back to when installed from it.

### Order of operations
For the above reasons, Ajour parses addon folders and match them to sources using this algorithm:
* Get all cached addon entries (Tukui, WowI, Git). Get the metadata from those source and build the addon from that.
* Lookup fingerprints for all non-cached addons against curse and build the addon from that.
* For any remaining addon folders that weren't matched from the previous 2, we check to see if it has the .toc metadata identifier that enables use to match to Curse, Tukui and WowI (in that order of preference) as a fallback.
* All remaining addon folders are returned as "Unknown" source

### Tip
If you want to make sure that Ajour uses a specific source for updates, delete the addon via Ajour and then install it via the `Catalog` using that source. Or alternatively via the `Install from URL` feature. Ajour will then always use that source when looking for updates for that addon.