# Outreach review, 16 November 2026

## Workshop review handoff to Promotion

The [FHIR workshop maintainer's replies](https://github.com/f-slg/aprende-fhir/issues/2#issuecomment-6883306980) arrived early on 15 November (Australia/Sydney), after the 13 November experiment deadline. Count one substantive external respondent after the deadline, not two leads. The maintainer accepted the repeatability finding, clarified that HAPI's recent-create cache explains the duplicate rejection, published a [fix](https://github.com/f-slg/aprende-fhir/pull/3) and explicitly requested a PowerShell retest.

Two consecutive full module runs against public HAPI R4 passed with distinct fictional identifiers. Both creates returned 201, both reads retained the identifier and omitted the intentional unknown field, and both deletions returned 200 with 410 on reread. An initial setup attempt returned 201 without a retained fixture ID, so its cleanup could not be confirmed. A separate diagnostic attempt was deleted and verified with 410. No real patient data was used.

Sent and verified [the requested public reply](https://github.com/f-slg/aprende-fhir/issues/2#issuecomment-6902803734) on 16 November, including the cleanup limitation. Next action: monitor for a substantive reply on 17 November. No reminder, new placement or product pitch. The resume workshop remains unanswered. The late response shows that a reproducible contribution led to a correction and an invited retest, but does not change the 13 November stop decision or establish a ChantLive need, rehearsal, pilot or repeat use.

## Vanessa Teague

Vanessa replied in the existing thread on 13 November at 2:43 pm Sydney time, acknowledging the resolution and wishing the project well. No question, new finding, retest or pilot was reported. No reply or draft needed. Continue passive inbox monitoring; no scheduled follow-up. The historical result remains one completed external ChantLive test with five findings.

## ChantLive rehearsal offer: Social Internet Unconference

Barsham directly requested contact with a community organiser who has a matching need. Artem (`zhiganov`) describes the need for a visible agenda during the [live opening circle](https://github.com/Citizen-Infra/social-internet-unconference/issues/19) and identifies late arrival orientation in the [format discussion](https://github.com/Citizen-Infra/social-internet-unconference/issues/6). The [format plan](https://github.com/Citizen-Infra/social-internet-unconference/blob/main/docs/plans/open-space-format-decision.md) proposes first trying the opening at a CIBC town hall. No date or unmet need beyond the documented workflow was assumed.

Read the full available public target thread, the relevant format discussion, repository README and current format plan; private coordination was not available. Checked for duplicate comments and used the existing authorised GitHub maintainer account to address the documented workflow in place. The comment offers a practical pinned chat baseline, not an advertisement or a replacement for the existing agenda. See [GitHub's acceptable use policy](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies).

[Exact offer sent and verified visible](https://github.com/Citizen-Infra/social-internet-unconference/issues/19#issuecomment-6906179562) at 2:08 pm Sydney time on 16 November. Offered to prepare three fictional cues for a five minute rehearsal to see what a late arrival finds on opening and reopening the link, and asked whether pinned chat already covers it. One contact made; no interest, start, completion or pilot confirmed. Outreach owns reply monitoring from 17 November; if the organiser opts in, prepare and verify the rehearsal and its fallback. Do not chase silence. Promotion should deduplicate against this placement.
