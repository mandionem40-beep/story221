# MIGRATION.md — Story221 : de Base44 vers Supabase + Vercel

> Document de l'**étape 0** (analyse seulement, aucun code modifié).
> Branche de travail : `migration`. **On ne touche jamais à `main`** (elle est synchronisée avec Base44).
> Date de l'analyse : 1er décembre 2026.

---

## En bref (à lire en premier)

- Story221 dépend de Base44 **partout** : connexion des utilisateurs, base de données (49 « entités »), 13 fonctions serveur, téléversement de fichiers, appels IA « intégrés » (texte, image, voix, vidéo), e-mails, connecteurs Instagram/Facebook, une tâche planifiée, et même l'hébergement des vidéos/logos (`media.base44.com`).
- **Aucune clé IA n'est utilisée directement aujourd'hui** dans le chemin normal : Base44 fournit l'IA « clé en main ». Hors de Base44, il faudra **vos propres comptes et clés** Google (Gemini/Veo), Anthropic (Claude) et une solution de voix.
- **Important — la vidéo longue n'existe pas encore** : le code actuel génère **un seul clip de 8 secondes**, quelle que soit la durée choisie (1 à 10 min). La durée ne change que le prix en diamants. L'enchaînement de clips décrit dans `base44/shared/VEO3_SPEC.md` est à construire (phase 3).
- **J'ai trouvé 5 failles de sécurité sérieuses** dans le code actuel (détail §6.1), dont deux permettent à n'importe qui d'obtenir des diamants gratuits. La migration est l'occasion de les corriger.
- Le design (noir profond, rouge LED, style cinéma) est dans `src/` (React + Tailwind) : **il sera conservé tel quel**, on change seulement « la tuyauterie » derrière.

---

## 1. Toutes les dépendances à Base44

### 1.1 Le SDK et les outils Base44

| Élément | Où | Ce que ça fait | Remplacement |
|---|---|---|---|
| `@base44/sdk` | `package.json`, `src/api/base44Client.js` | Client unique pour données, connexion, fonctions, fichiers, IA | `@supabase/supabase-js` + petites fonctions d'appel à nos routes API |
| `@base44/vite-plugin` | `vite.config.js` | Proxy `/api`, éditeur visuel Base44, suivi analytique, notifications HMR | Supprimé (config Vite standard) |
| `src/lib/app-params.js` | lit `app_id`, `access_token` dans l'URL / localStorage | Paramètres propres à Base44 | Supprimé |
| `src/lib/AuthContext.jsx` | appelle `/api/apps/public/...public-settings` + `base44.auth.*` | État de connexion | Réécrit avec Supabase Auth |
| `createAxiosClient` (import interne du SDK) | `AuthContext.jsx` | Appel HTTP interne | Supprimé |
| `base44/` (dossier) | config, entités, fonctions, workflows, connecteurs | Le « backend » Base44 | Remplacé par `supabase/` (migrations SQL, Edge Functions) + `api/` (routes Vercel) |
| `base44 dev` / `README.md` / `AGENTS.md` | | Mode de travail Base44 | Nouveau README (sur la branche migration uniquement) |

### 1.2 Authentification (connexion)

Utilisé dans `Login.jsx`, `Register.jsx`, `ForgotPassword.jsx`, `ResetPassword.jsx`, `CompleteProfile.jsx`, `OAuthConsent.jsx`, `ProtectedRoute.jsx`, `Layout.jsx`, `AuthContext.jsx`, `Profile.jsx`, `AttributionSurvey.jsx`, `ReferralDashboard.jsx`.

| Appel Base44 | Équivalent Supabase |
|---|---|
| `auth.register` + `verifyOtp` + `resendOtp` (code reçu par e-mail) | `supabase.auth.signUp` + `verifyOtp({ type: 'signup' })` + `resend` |
| `auth.loginViaEmailPassword` | `signInWithPassword` |
| `auth.loginWithProvider('google' / 'apple')` | `signInWithOAuth({ provider: 'google' / 'apple' })` |
| `auth.resetPasswordRequest` / `resetPassword` | `resetPasswordForEmail` / `updateUser({ password })` |
| `auth.me` | `getUser()` + lecture de la table `profiles` |
| `auth.updateMe({...})` (6 endroits) | `update` sur `profiles` **limité aux champs autorisés** (voir §6.1) |
| `auth.logout`, `redirectToLogin`, `setToken`, `isAuthenticated` | `signOut`, navigation vers `/login`, gestion de session Supabase |

### 1.3 Données (entités)

49 entités, utilisées dans ~60 fichiers de `src/`. Détail complet au §2. Les écrans qui en utilisent le plus : `SuperAdmin.jsx` (16 entités), `ReelCard.jsx`, `reels-feed.js`, `Create.jsx`, `QuickCreate.jsx`, `Profile.jsx`, onglets `components/admin/*`.

**Temps réel** (`.subscribe`) utilisé dans : `Create.jsx` et `QuickCreate.jsx` (progression de génération), `NotificationBell.jsx`, `MessageThread.jsx`, `Messages.jsx`, `PollCard.jsx`, `MarketingAnalyticsTab.jsx` → remplacé par **Supabase Realtime**.

### 1.4 Fonctions serveur Base44 (13) — détail au §3

`generate-media`, `claude-director`, `deduct-diamonds`, `refund-diamonds`, `auto-edit-video`, `generate-demo-video`, `paydunya-initiate`, `paydunya-ipn`, `process-referral`, `process-scheduled-campaigns`, `publish-to-socials`, `instagram-publish`, `verify-places`.
Modules partagés : `ai-orchestrator.ts`, `creative-director.ts`, `credit-service.ts`, `paydunya.ts`, `place-verifier.ts`, `discord-notify.ts`.

### 1.5 Fichiers

- `integrations.Core.UploadFile` dans 6 écrans : `CreateForm.jsx`, `ChatCreation.jsx`, `VideoEditor.jsx`, `Profile.jsx` (photo de profil), `AiReferencesTab.jsx`, `AiReferenceDialog.jsx` → **Supabase Storage**.
- **53 liens en dur vers `media.base44.com`** (logo, icônes PWA dans `public/manifest.json` et `index.html`, vidéos de la page d'accueil, cartes « hero », vidéos de catégories `quick-create-data.js`…). Ces fichiers doivent être **téléchargés et ré-hébergés** avant de quitter Base44, sinon ils disparaîtront.
- `public/sw.js` met en cache les vidéos de `media.base44.com` → à adapter au nouveau domaine.

### 1.6 Intégrations IA « intégrées » de Base44

| Intégration Base44 | Où | Remplacement direct |
|---|---|---|
| `Core.InvokeLLM` (modèles `gemini_3_1_pro`, `claude_sonnet_4_6`, `gemini_3_flash`, recherche web incluse) | `creative-director.ts`, `auto-edit-video`, `generate-demo-video`, `place-verifier.ts` ; **et côté navigateur** dans `InfluencerCreate.jsx` et `TopicSuggestions.jsx` | API Claude (SDK officiel `@anthropic-ai/sdk`) et API Gemini, **uniquement côté serveur** |
| `Core.GenerateImage` | `ai-orchestrator.ts` (portraits des personnages, image de secours) | API Gemini (modèle image) |
| `Core.GenerateSpeech` (voix « river », « storm »…) | `ai-orchestrator.ts`, `generate-demo-video` | Voix Gemini (TTS) ou prestataire de voix (ElevenLabs…) — **le wolof est un point à tester** (§6) |
| `Core.GenerateVideo` (1 clip de 6–8 s) | `ai-orchestrator.ts`, `auto-edit-video`, `generate-demo-video` | API Veo 3.1 (opérations longues, voir §4) |
| `Core.SendEmail` | `components/admin/ContactsTab.jsx` (envoi depuis le navigateur !) | Route serveur + service d'e-mail (Resend, ou SMTP configuré dans Supabase) |

### 1.7 Connecteurs, tâches planifiées, secrets

- **Connecteurs** `base44/connectors/instagram.jsonc` et `facebook_pages.jsonc` : Base44 garde les jetons Meta du compte officiel Story221. Hors Base44 → **créer votre propre application Meta** (développeurs Facebook), faire valider les permissions par Meta, stocker le jeton côté serveur.
- **Tâche planifiée** `base44/workflows/Campagnes Programmees Auto.jsonc` : toutes les heures (fuseau Africa/Dakar) appelle `process-scheduled-campaigns`. → **Supabase Cron** (pg_cron) ou **Vercel Cron**. Remarque : cette fonction exige un utilisateur admin connecté ; appelée par le planificateur elle échoue probablement aujourd'hui.
- **Secrets lus par le code** (noms tels qu'ils existent dans Base44) : `PAYDUNYA_MASTER_KEY`, `PAYDUNYA_PRIVATE_KEY`, `PAYDUNYA_TOKEN`, `DISCORD_WEBHOOK_URL`, `BASE44_APP_ID`, et deux noms inhabituels : `gemini-2.5-pro` (clé Gemini) et `Anthropic` (clé Claude). Ils seront renommés proprement (§5).
- **Paiements** : seul **PayDunya** est réellement branché (agrégateur mobile money : Orange Money, Wave, Free Money… selon votre compte PayDunya). Les paquets `@stripe/*` sont installés mais **jamais utilisés** → on les retirera. On garde PayDunya.

---

## 2. Entités Base44 → tables Supabase

Règles communes à toutes les tables :
- `id uuid` (clé), `created_at`, `updated_at`, `created_by uuid → auth.users` (remplace `created_by_id` de Base44).
- **RLS activé partout**. « Propriétaire » = `created_by = auth.uid()`.
- Rôles : `is_admin()` = rôle `admin` ou `super_admin` ; `is_super_admin()` = rôle `super_admin` (petites fonctions SQL qui lisent `profiles.role`).
- Les listes (tags, images…) deviennent des colonnes `text[]` ; les objets complexes (scènes, personnages) deviennent `jsonb`.
- Les identifiants texte (`reel_id`, `generation_id`…) deviennent de vraies **clés étrangères** avec suppression en cascade quand c'est logique.
- Les compteurs (`views`, `likes`, `share_count`, `diamonds`…) ne sont **plus modifiables depuis le navigateur** : ils passent par des fonctions serveur.

### 2.1 Comptes et argent

| Entité Base44 | Table Supabase | Colonnes principales | Relations | RLS (nouvelle règle) |
|---|---|---|---|---|
| **User** (intégrée) | `auth.users` (géré par Supabase) **+** `profiles` | username, bio, country, phone, phone_country, avatar_url, role (`user`/`admin`/`super_admin`), account_status (`active`/`suspended`/`banned`), free_trial_used, has_purchased, is_premium, last_login, referral_code (unique), referred_by, referral_rewarded, attribution_completed | `profiles.id = auth.users.id` | Lecture : profil public limité (username, avatar, bio) pour tous ; profil complet pour soi et admins. Modification par soi : **seulement** username, bio, country, phone, avatar_url, last_login, attribution_completed. role / status / diamants / parrainage : **serveur ou super admin uniquement** |
| (solde) | `diamond_balances` (user_id, balance ≥ 0) | séparé pour qu'aucune règle ne permette de le modifier depuis le navigateur | 1 ligne par utilisateur | Lecture : soi + admins. **Aucune écriture** côté navigateur |
| **Transaction** | `diamond_ledger` (registre) | type (`purchase`, `reserve`, `capture`, `refund`, `referral`, `admin_adjustment`, `free_trial`), amount (+/–), balance_after, reference (**unique** → anti-doublon), job_id, payment_id, description, price_fcfa, pack_name | → profiles, generation_jobs, payments | Lecture : soi + admins. **Aucune écriture** côté navigateur (aujourd'hui `create: true` = faille) |
| **DiamondPack** | `diamond_packs` | name, diamonds, price_fcfa, popular, active, display_order | | Lecture : tous. Écriture : admins |
| — (nouveau) | `payments` | provider (`paydunya`), provider_token (unique), user_id, pack_id, amount_fcfa, diamonds, status (`pending`/`completed`/`failed`/`cancelled`), mode (`test`/`live`), raw_ipn jsonb, confirmed_at | → profiles, diamond_packs | Lecture : soi + admins. Écriture : serveur seulement |
| **Expense** | `expenses` | category (enum), description, amount_fcfa, date, recurring | | Admins |
| **AdminLog** | `admin_logs` | action, details, target_user_id | | Admins (lecture), écriture serveur/admins |

### 2.2 Création IA

| Entité | Table | Colonnes principales | Relations | RLS |
|---|---|---|---|---|
| **Generation** | `generations` | type (13 valeurs), provider, title, synopsis, prompt, enhanced_script, scenes jsonb, characters jsonb, storyboard jsonb, dialogues jsonb, subtitles jsonb, continuity_notes, status, pipeline_step, cost_diamonds, duration_minutes, language, style, format, voice, music, resolution, result_url, voice_url, result_type, ad_* (sector, brand_name, logo_url, message, colors, concept, slogan, cta, private_use), is_published, reel_id, reference_images text[] | → profiles, reels | Lecture/suppression : propriétaire + super admin. Création : propriétaire **mais cost_diamonds, status, result_url calculés côté serveur** |
| — (nouveau) | `generation_jobs` | generation_id, user_id, kind (`generation`/`montage`/`demo`/`adjustment`), status (`queued`/`running`/`completed`/`failed`/`cancelled`), progress 0–100, current_step, attempts, max_attempts, next_run_at, locked_until, last_error, diamonds_reserved, ledger_reserve_id | → generations | Lecture : propriétaire + admins. Écriture : serveur seulement |
| — (nouveau) | `generation_segments` | job_id, index, scene_number, prompt, status, veo_operation_id, storage_path, duration_s, reference_images, cost_usd_estimate, attempts, error | → generation_jobs | Lecture : propriétaire + admins. Écriture : serveur |
| **Draft** | `drafts` | title, source_type, prompt, video_url, preset_*, category_*, media_type, duration_minutes, language, voice, music, format, reference_images text[], reference_video | | Propriétaire uniquement |
| **Montage** | `montages` | source_video_url, preset_id, preset_name, prompt, status, cost_diamonds, duration_minutes, result_url, montage_plan | → montage_presets | Propriétaire + super admin |
| **MontageAdjustment** | `montage_adjustments` | montage_id, prompt, status, cost_diamonds, result_url | → montages | Propriétaire + super admin |
| **MontagePreset** | `montage_presets` | name, emoji, description, technical_description, active, display_order | | Lecture : tous ; écriture : admins |
| **PlatformDemo** | `platform_demos` | url, rights_confirmed, confirmed_at, prompt, status (+`blocked`), cost_diamonds, duration_minutes, result_url, voice_url, block_reason | | Propriétaire + super admin |
| **BlockedDomain** | `blocked_domains` | domain, category, reason, active | | Admins |
| **Character** | `characters` | name, description, appearance, category, color, visual_style, personality_traits text[], voice, image_url, age, personality, clothing, emotions, speech_style, reference_image_url, share_enabled | | Lecture : propriétaire ou `share_enabled = true` ; écriture : propriétaire |
| **UserReference** | `user_references` | image_url, type (person/product/character), label, description, locked, visual_analysis, generation_ids uuid[], fidelity_warning | | Propriétaire + super admin |
| **ProjectMemory** | `project_memories` | project_key, title, characters, places, style, palette, timeline, continuity_notes, creative_decisions, last_generation_id | | Propriétaire + admins |
| **UserCreativeProfile** | `user_creative_profiles` | preferred_styles/languages/formats text[], recurring_corrections, preferences_summary, avg_rating, total_ratings, total_generations | 1 par utilisateur | Propriétaire + admins |
| **GenerationSatisfaction** | `generation_satisfaction` | generation_id, rating, improvement_tags text[], comment | → generations | Propriétaire (écrit), admins (lisent) |
| **CorrectionRecord** | `correction_records` | generation_id, reason (enum), detail, from_state, to_state | → generations | Idem |
| **FailurePattern** | `failure_patterns` | error_type, category, step, model, lesson, description, occurrence_count, active, display_order | | Admins |
| **AIReference** | `ai_references` | name, description, tags, category, media_url, media_type, active, display_order, author_name | | Lecture : tous ; écriture : admins |
| **PlaceReference** | `place_references` | name, category, visual_description, keywords text[], location, verified, verified_at, active, display_order | | Lecture : tous ; écriture : admins |
| **CategoryTemplate** | `category_templates` | category_id, category_label, master_prompt, variable_fields, family_members, active | | Lecture : tous ; écriture : admins |
| **ScenarioTemplate** | `scenario_templates` | title, emoji, description, image_url, requires_second_character, active, display_order | | Lecture : tous ; écriture : admins |
| **Series** | `series` | title, season_number, description, cover_image_url | | Propriétaire (+ super admin en lecture) |
| **Influencer** | `influencers` | name, bio, avatar_url, character_id, category, appearance, color, visual_style, personality_traits, personality_profile, speech_samples, frozen_voice, frozen_language, content_themes, compteurs | → characters | Lecture : tous ; écriture : propriétaire (compteurs : serveur) |
| **InfluencerSchedule** | `influencer_schedules` | influencer_id, scheduled_date, status, topic, topic_description, generation_id, duration_minutes, format, music | → influencers, generations | Propriétaire + super admin |

### 2.3 Fil Reels et social

| Entité | Table | Colonnes | Relations | RLS |
|---|---|---|---|---|
| **Reel** | `reels` | generation_id, title, description, video_path / video_url, thumbnail_url, type, views, trending_score, author (via profiles), influencer_id, share_count, hidden, featured | → generations, profiles, influencers | Lecture : tous si `hidden = false` (admins voient tout). Création : propriétaire **seulement pour sa propre génération terminée**. Modification titre/description : propriétaire ; hidden/featured : admins ; compteurs : fonction serveur |
| **Like** | `likes` | reel_id, user_id — **unique (reel_id, user_id)** | → reels | Lecture : tous ; création/suppression : soi |
| **Comment** | `comments` | reel_id, parent_id, content, pinned, hidden | → reels, comments | Lecture : tous (sauf `hidden`) ; écriture : auteur ; modération : admins + auteur du reel pour épingler |
| **Favorite** | `favorites` | reel_id, user_id (unique) | → reels | Soi |
| **Follow** | `follows` | follower_id, followed_id (unique, pas soi-même) | → profiles | Lecture : tous (compteurs publics) ; écriture : soi |
| **InteractionHistory** | `interaction_history` | reel_id, interaction_type, reel_author_id | → reels | Soi |
| **Report** | `reports` | reel_id, comment_id, reason, status | | Création : soi ; lecture : soi + admins ; traitement : admins |
| **Notification** | `notifications` | recipient_id, source_user_id, reel_id, type (12 valeurs), title, body, data jsonb, read, grouped_count | → profiles | Lecture/modif/suppression : destinataire. **Création : serveur seulement** (aujourd'hui n'importe qui peut en créer pour n'importe qui) |
| **NotificationPreference** | `notification_preferences` | notification_type, enabled (unique par utilisateur+type) | | Soi |
| **ShowcaseVideo** | `showcase_videos` | title, subtitle, tags, video_url, thumbnail_url, active, display_order | | Lecture : tous ; écriture : admins |

Les compteurs de likes/commentaires/abonnés seront calculés par la base (vues ou déclencheurs), plus par le navigateur.

### 2.4 Messagerie, marketing, réglages

| Entité | Table | RLS |
|---|---|---|
| **Conversation** | `conversations` (subject, category, type, status, campaign_id, owner_id, last_message_at, unread_count) | Propriétaire de la conversation + super admin |
| **Message** | `messages` (conversation_id, content, sender_role, owner_id, read) | Idem ; `sender_role = 'admin'` seulement si l'auteur est admin |
| **Campaign** | `campaigns` | Super admin |
| **MessageTemplate** | `message_templates` | Admins |
| **Poll** / **PollVote** | `polls`, `poll_votes` (unique poll+user) | Sondage : lecture tous, écriture super admin ; vote : soi, une fois |
| **Feedback** | `feedback` | Création soi ; lecture soi + super admin |
| **MarketingCampaign** | `marketing_campaigns` | Admins |
| **MarketingInfluencer** | `marketing_influencers` | Lecture tous ; écriture admins |
| **UserAttribution** | `user_attributions` | Création soi ; lecture admins |
| **ReferralClick** | `referral_clicks` | Création via fonction serveur ; lecture parrain + super admin |
| **SocialLink** | `social_links` | Lecture tous ; écriture admins |
| **SiteContent** | `site_content` (key unique, value, category) | Lecture tous ; écriture admins. Attention : certaines clés (pixels, config IA) ne doivent pas contenir de secrets puisqu'elles sont publiques |
| **AppSetting** | `app_settings` | Admins (lecture serveur pour l'auto-publication) |

### 2.5 Stockage (Supabase Storage)

| Bucket | Public ? | Contenu |
|---|---|---|
| `public-media` | **Public** (lecture) | Vidéos/miniatures **publiées** dans le fil, avatars, vidéos vitrines, logo, références IA admin |
| `private-media` | **Privé** (liens signés temporaires) | Brouillons, résultats non publiés, segments Veo intermédiaires, images de référence des utilisateurs (visages, logos de marque) |

Règle : à la publication d'un Reel, le serveur **copie** la vidéo finale de `private-media` vers `public-media`. Les chemins sont rangés par utilisateur (`user_id/...`) et la RLS de Storage interdit d'écrire dans le dossier d'un autre.

---

## 3. Fonctions backend : ce qu'elles deviennent

Choix général : **routes API Vercel** (dossier `api/`) pour ce que le site appelle directement ; **Supabase Edge Functions + Cron** pour le travail en arrière-plan (génération longue) et les tâches planifiées. Toutes les clés restent côté serveur.

| Fonction Base44 | Devient | Changements importants |
|---|---|---|
| `generate-media` | Route Vercel `POST /api/generations` (crée la tâche, **réserve** les diamants, répond tout de suite) + Edge Function `process-jobs` (fait le travail par étapes) | Ne plus attendre la fin dans la requête web. Le **coût est recalculé côté serveur** (aujourd'hui le navigateur l'envoie). |
| `claude-director` | Module serveur partagé (appelé par `process-jobs`) | Appel direct Claude (SDK officiel) ; Gemini en secours |
| `deduct-diamonds` | **Supprimée** → fonction SQL `reserve_diamonds()` (une seule opération atomique) | Plus appelable directement par le navigateur |
| `refund-diamonds` | **Supprimée côté navigateur** → `refund_diamonds()` appelée uniquement par le serveur quand une tâche échoue | Aujourd'hui **faille** : n'importe qui peut se « rembourser » n'importe quel montant |
| `auto-edit-video` | Même modèle tâche asynchrone (`kind = 'montage'` / `'adjustment'`) | |
| `generate-demo-video` | Tâche asynchrone (`kind = 'demo'`) | Garde la vérification des domaines bloqués et l'alerte de volume |
| `paydunya-initiate` | Route Vercel `POST /api/payments/paydunya/initiate` | Crée une ligne `payments` (`pending`) ; prix lu en base, jamais depuis le navigateur ; URL de retour fixe (pas déduite de l'en-tête « referer ») |
| `paydunya-ipn` | Route Vercel `POST /api/payments/paydunya/ipn` | Vérification auprès de PayDunya (`confirm/{token}`), comparaison montant + paquet avec la ligne `payments`, crédit **atomique et unique** (§4.3) |
| `process-referral` | Route Vercel `POST /api/referral` (track_click, get_stats, track_signup) + **déclencheur en base** pour la récompense | La récompense est donnée par le serveur quand un premier Reel est réellement publié, pas sur simple demande |
| `process-scheduled-campaigns` | Edge Function + **Supabase Cron** toutes les heures | Authentifiée par un secret de planificateur, plus par un utilisateur admin |
| `publish-to-socials` / `instagram-publish` | Routes Vercel réservées aux **admins** | Jetons Meta stockés côté serveur ; aujourd'hui **n'importe quel utilisateur** peut publier sur le compte Instagram officiel de Story221 |
| `verify-places` | Route Vercel `POST /api/places/verify` (ou fonction SQL) | Simple recherche en base |
| `SendEmail` (navigateur) | Route Vercel `POST /api/admin/email` (admins) | |
| `InvokeLLM` (navigateur : influenceur, sujets) | Routes Vercel `POST /api/ai/influencer-profile`, `/api/ai/topic-suggestions` | Plus aucun appel IA depuis le navigateur |
| Compteurs vues/partages/trending | Fonctions SQL `increment_reel_view()`, `increment_reel_share()`, calcul du trending par Cron | Fini les mises à jour directes par le navigateur |
| Suppression de compte (`User.delete` dans Profile) | Route Vercel `POST /api/account/delete` | Supprime aussi les fichiers |
| Actions Super Admin sur les utilisateurs (diamants, statut, rôle, suppression) | Routes Vercel `/api/admin/*` vérifiant le rôle | Ajustement de diamants via le registre ; journal `admin_logs` |

---

## 4. Ce qui ne marchera plus hors de Base44 et doit être appelé directement

### 4.1 IA

| Besoin | Fournisseur direct | Notes |
|---|---|---|
| Direction créative (scénario, scènes, prompts) | **Claude** — modèle recommandé `claude-opus-5-5` (le plus récent ; `claude-sonnet-5-5` est une option moins chère si vous le décidez) | SDK officiel `@anthropic-ai/sdk`, sortie JSON structurée, côté serveur uniquement. Le code actuel vise un vieux modèle (`claude-sonnet-4-20250514`). Prix indicatif Opus 5.5 : 4 $ / million de jetons en entrée, 20 $ en sortie. |
| Secours texte + analyse d'images + recherche web | **Gemini** (API Google AI) | Remplace `InvokeLLM` avec `add_context_from_internet` |
| Images (portraits, vignettes) | **Gemini (modèle image)** | Remplace `GenerateImage` |
| Voix | **Gemini TTS** ou un prestataire de voix | Remplace `GenerateSpeech`. Les noms de voix actuels (« river », « storm ») n'existeront plus → nouvelle correspondance dans `src/lib/voice-catalog.js` |
| Vidéo | **Veo 3.1** (via API Gemini ; Vertex AI plus tard si gros volume) | Clips de 8 s, opérations longues à interroger (« polling ») |
| Montage final (assembler les clips) | Pas fourni par Veo | Voir §4.2 |

### 4.2 Génération vidéo longue (1 à 10 minutes) — architecture asynchrone

Une vidéo de 10 min = environ **75 clips de 8 s**. Impossible dans une seule requête web. Plan :

1. **Lancement** (`POST /api/generations`) : vérifie le compte, calcule le prix, **réserve** les diamants, crée `generations` + `generation_jobs` (`queued`), répond immédiatement avec l'identifiant.
2. **Moteur** (Edge Function `process-jobs`, déclenchée **chaque minute** par Supabase Cron, et aussi juste après le lancement) : prend quelques tâches « prêtes » en les **verrouillant** (pour qu'un même travail ne soit jamais fait deux fois), puis avance chaque tâche d'**une étape courte** :
   `script` (Claude) → `découpage` en segments de 8 s → `personnages` (images) → pour chaque segment : `envoi à Veo` → `vérification` à la minute suivante → `téléchargement` + rangement dans `private-media` → … → `assemblage` → `terminé`.
3. **Suivi dans l'interface** : `progress` et `current_step` mis à jour à chaque étape, transmis en direct (Realtime) à `Create.jsx` / `QuickCreate.jsx` (barre de progression réelle, l'utilisateur peut fermer l'appli et revenir).
4. **Reprise** : chaque segment terminé est conservé. En cas d'erreur passagère, on réessaie plus tard (`attempts`, `next_run_at`, délai croissant) **sans refaire les segments déjà réussis**. Après N échecs → `failed` + **remboursement automatique** + notification + alerte Discord.
5. **Continuité** : chaque segment reçoit jusqu'à 3 images de référence (personnages/décor) et, si possible, la dernière image du segment précédent ; « Extend » pour prolonger un même plan (cf. `VEO3_SPEC.md`).
6. **Assemblage** : Veo ne fusionne pas les clips. Deux options à choisir en phase 3 :
   - **A (simple, recommandée pour démarrer)** : lecteur « playlist » qui enchaîne les segments sans coupure visible ; aucun serveur vidéo à gérer. Limite : le téléchargement/partage vers Instagram nécessite un fichier unique.
   - **B (complète)** : petit service de montage avec `ffmpeg` (par ex. Google Cloud Run) qui produit un seul MP4 + une version compressée pour mobile. Plus de travail et un coût en plus.
7. **Garde-fous avant envoi à Veo** : le prompt passe par un contrôle (célébrités, marques, catégories sensibles) — §6.3.

### 4.3 Diamants et paiements

**Registre** : toute variation de solde = 1 ligne dans `diamond_ledger` avec une `reference` unique. Le solde (`diamond_balances`) est modifié **dans la même opération SQL** que l'écriture au registre (fonctions SQL « SECURITY DEFINER », appelables seulement par le serveur).

**Cycle d'une génération** :
- `reserve_diamonds(user, job, montant)` → vérifie compte actif et solde suffisant (ou essai gratuit), débite, écrit `reserve`. Si le solde manque : refus, rien n'est créé.
- Succès → `capture` (la réservation devient définitive).
- Échec définitif → `refund_diamonds(job)` → recrédite, écrit `refund`. La `reference` unique (`refund_<job>`) empêche tout double remboursement.

**Paiement PayDunya (mode test d'abord)** :
1. `initiate` : lit le paquet en base, crée `payments` (`pending`, montant, diamants, mode test), appelle PayDunya (URL de base « sandbox » en test), renvoie l'URL de paiement.
2. Le navigateur revient sur `/app/diamonds?status=success` → **n'accorde rien**, affiche « paiement en cours de vérification » et attend (Realtime) que le solde change.
3. `ipn` (notification de PayDunya) : on **ne fait pas confiance au contenu reçu** ; on rappelle PayDunya `confirm/{token}`, on vérifie `status = completed`, le montant et que le jeton correspond à une ligne `payments` `pending`. Puis, en une seule opération : `payments → completed` + crédit + ligne `purchase` (référence `paydunya_<token>` unique).
4. **Doublons** : deuxième IPN pour le même jeton → réponse « déjà traité », aucun crédit. **Échecs/annulations** → `payments` passe à `failed`/`cancelled`, rien n'est crédité. **Montant différent** → refus + alerte.
5. Un petit Cron vérifie les paiements restés `pending` depuis plus de 30 min auprès de PayDunya (au cas où l'IPN se perd).

---

## 5. Variables d'environnement (noms seulement)

**Côté navigateur (Vercel, publiques — aucune valeur secrète)**
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY` (clé « publique » Supabase, protégée par la RLS)
- `VITE_APP_URL`

**Côté serveur (Vercel — jamais préfixées `VITE_`)**
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY` (**jamais** dans le navigateur ni dans le code)
- `ANTHROPIC_API_KEY`
- `GEMINI_API_KEY` (Gemini + Veo 3.1 + images + voix)
- `PAYDUNYA_MASTER_KEY`, `PAYDUNYA_PRIVATE_KEY`, `PAYDUNYA_TOKEN`, `PAYDUNYA_MODE` (`test` ou `live`)
- `APP_URL` (adresse publique du site, pour les URL de retour et d'IPN)
- `CRON_SECRET` (protège les routes appelées par le planificateur)
- `SUPER_ADMIN_EMAILS` (liste d'e-mails promus super admin à leur inscription — optionnel, voir §6.4)
- `DISCORD_WEBHOOK_URL` (alertes)
- `RESEND_API_KEY` (ou autre service d'e-mail)
- `META_APP_ID`, `META_APP_SECRET`, `META_PAGE_ACCESS_TOKEN`, `INSTAGRAM_BUSINESS_ACCOUNT_ID` (auto-publication — plus tard)

**Côté Supabase (secrets des Edge Functions)** : `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `DISCORD_WEBHOOK_URL`, `CRON_SECRET`, `PAYDUNYA_*` si la vérification des paiements en attente y est faite. (`SUPABASE_URL` et `SUPABASE_SERVICE_ROLE_KEY` sont fournis automatiquement aux Edge Functions.)

**Dans Supabase Auth** (tableau de bord, pas dans le code) : identifiants Google OAuth, identifiants Apple, réglages SMTP.

---

## 6. Risques et ce que vous devez faire vous-même

### 6.1 Failles de sécurité trouvées dans le code actuel (corrigées par la migration)

1. **Diamants gratuits par remboursement** : `refund-diamonds` crédite le montant demandé par le navigateur, pour n'importe quel identifiant inventé.
2. **Génération gratuite** : le navigateur fixe lui-même `cost_diamonds` en créant la génération (`Create.jsx`, `QuickCreate.jsx`, `CreateInfluencerContent.jsx`) ; le serveur l'utilise tel quel → on peut mettre 0.
3. **Transactions et notifications falsifiables** : la règle `create: true` permet à tout utilisateur de créer de fausses lignes d'achat ou des notifications pour d'autres.
4. **Publication sur le compte Instagram/Facebook officiel** par n'importe quel utilisateur connecté.
5. **Compteurs modifiables par tous** : `Reel.update` (vues, partages, score « trending ») depuis le navigateur ; selon la règle de mise à jour de son profil, un utilisateur pourrait aussi modifier ses propres champs sensibles via `updateMe`.

### 6.2 Risques techniques et financiers

- **Coût réel de Veo 3.1** (ordre de grandeur, **à vérifier sur la page de prix Google** au moment du lancement) : environ 0,15 $/s en version « Fast » et 0,40 $/s en version standard avec audio. Donc **1 min ≈ 9 à 24 $** et **10 min ≈ 90 à 240 $** de coût API. Le barème actuel (10 💎 par minute de vidéo) doit être comparé au prix de vente du diamant (table `DiamondPack`) : **risque de perte sur chaque vidéo longue**. À valider avant la phase 3.
- **Mots de passe** : les mots de passe Base44 ne sont pas exportables. Les utilisateurs existants devront faire « mot de passe oublié » (ou se connecter avec Google). Prévoir un message.
- **Export des données Base44** : à faire avant la bascule (export CSV par entité depuis le tableau de bord Base44, ou script). Les identifiants changent (texte → uuid) : un script de correspondance sera nécessaire.
- **Fichiers sur `media.base44.com`** : à télécharger et ré-héberger tant que le compte Base44 est actif.
- **Wolof** : la qualité des voix Wolof chez Google n'est pas garantie ; prévoir un test et éventuellement un autre fournisseur de voix.
- **Interface en wolof** : aujourd'hui l'interface est **seulement en français** (le wolof n'est qu'une langue de génération). Ajouter le wolof à l'interface = un vrai chantier de traduction (fichiers de textes + relecture par un locuteur). Proposé en phase 6.
- **Limites de temps** des fonctions (Vercel ~5 min max selon l'offre, Edge Functions Supabase quelques minutes) : d'où le découpage en petites étapes.
- **Apple Sign-In** nécessite un compte Apple Developer (99 $/an).
- **Meta (Instagram/Facebook)** : validation de l'application par Meta, parfois plusieurs semaines.
- **Base44 continue de fonctionner** pendant la migration : rien ne casse pour vos utilisateurs tant que la bascule finale n'est pas décidée.

### 6.3 Garde-fous de contenu (à garder et renforcer)

Aujourd'hui ils n'existent **que sous forme d'instructions dans le prompt** de Claude (`creative-director.ts`) et dans `VEO3_SPEC.md` :
- pas de visages de personnes réelles sans image fournie par l'utilisateur pour son propre usage ;
- pas de logos d'opérateurs/marques reproduits sans visuels fournis par la marque ;
- domaines sensibles bloqués pour les démos (`BlockedDomain`).
**Proposition** : en plus du prompt, un **contrôle serveur avant chaque envoi à Veo/Gemini image** (Claude classe la demande : célébrité réelle ? marque tierce ?) avec refus clair à l'utilisateur et **aucun diamant débité**. Les logos ne sont jamais téléchargés automatiquement : seule l'image téléversée par la marque (`ad_logo_url`, bucket privé) est utilisée.

### 6.4 Super Admin

Aucun identifiant n'est écrit dans le code (vérifié). Méthode prévue : l'admin **s'inscrit normalement**, puis il est promu par **une commande SQL** dans Supabase (`update profiles set role = 'super_admin' where ...`) **ou** automatiquement si son e-mail figure dans `SUPER_ADMIN_EMAILS`. Le rôle ne peut jamais être changé depuis le navigateur par l'utilisateur lui-même.

### 6.5 Coûts de stockage et de bande passante (estimation)

Hypothèses : vidéo mobile compressée en 720p ≈ **10–15 Mo par minute** (les fichiers bruts de Veo sont plus lourds ; on gardera une version compressée pour le fil).

- **Offre Supabase Free** : 1 Go de fichiers, 5 Go de bande passante/mois, fichiers de 50 Mo max → **suffisant seulement pour les tests**.
- **Offre Supabase Pro** (≈ 25 $/mois, prix à vérifier) : ~100 Go de stockage inclus puis ≈ 0,02 $/Go/mois ; ~250 Go de bande passante inclus puis ≈ 0,09 $/Go (moins cher quand c'est servi par le cache).
- **Exemple** : 1 000 vidéos d'1 min publiées ≈ 15 Go stockés (≈ inclus). Mais si chacune est regardée 500 fois : 1 000 × 500 × 15 Mo ≈ **7,5 To** de bande passante ≈ **600 à 700 $/mois**. **C'est la bande passante qui coûte, pas le stockage.**
- Réductions prévues : vidéo compressée + miniature légère pour le fil, chargement seulement de la vidéo visible (déjà en partie dans `gallery-video.jsx`), cache du service worker, et plus tard possibilité de déplacer les vidéos publiques vers un stockage sans frais de sortie (ex. Cloudflare R2) si le trafic explose.
- Vercel : l'offre gratuite « Hobby » est réservée à un usage non commercial → prévoir **Vercel Pro (~20 $/mois)** pour le lancement.

### 6.6 Ce que vous devez faire vous-même (je vous guiderai pas à pas)

1. Créer (ou me laisser créer via la connexion déjà disponible) le **projet Supabase** — de préférence région Europe (la plus proche du Sénégal).
2. Créer/relier le **projet Vercel** à la branche `migration` (déploiement d'essai uniquement).
3. Créer les **clés API** : Google AI Studio (Gemini/Veo), Anthropic, et les coller **vous-même** dans Vercel / Supabase (jamais dans le chat).
4. Configurer **Google OAuth** (console Google Cloud) et, si voulu, **Apple**.
5. Récupérer les **clés PayDunya de test** (sandbox) dans votre compte PayDunya.
6. **Exporter les données** et les fichiers depuis Base44 avant la bascule.
7. Décider : prix des diamants vs coût Veo ; option d'assemblage A ou B ; fournisseur de voix wolof ; traduction de l'interface en wolof (qui relit ?).
8. Tester chaque phase sur votre téléphone (je vous donnerai une liste).

---

## 7. Plan des phases

Chaque phase : travail sur `migration` → tests → résumé en français simple → **votre accord avant la suivante**.

| # | Phase | Contenu | Difficulté |
|---|---|---|---|
| 1 | **Base** | Projet Supabase ; toutes les tables du §2 avec RLS ; buckets Storage ; fonctions SQL diamants ; Supabase Auth (e-mail + code, Google) ; nouveau client Supabase dans `src/` ; premier déploiement d'essai Vercel depuis `migration` ; tests automatiques des règles RLS | 🟠 Moyenne |
| 2 | **Remplacement des appels Base44** | Écran par écran : connexion/inscription, profil, accueil, bibliothèque, brouillons, personnages, messagerie, onglets admin simples ; téléversements → Storage ; Realtime ; retrait du SDK et du plugin Base44 ; rapatriement des fichiers `media.base44.com` | 🟠 Moyenne (beaucoup de fichiers, peu de difficulté chacun) |
| 3 | **Moteur IA** | Claude (direction créative) + Gemini (secours, images, voix) + Veo 3.1 ; tables `generation_jobs`/`generation_segments` ; Edge Function `process-jobs` + Cron ; reprise et remboursement auto ; progression en direct ; garde-fous serveur ; montage/démo ; assemblage (option A d'abord) | 🔴 Difficile |
| 4 | **Diamants et paiements** | Registre, réservation/capture/remboursement ; PayDunya en **mode test** : initiation, IPN vérifiée, doublons, échecs, vérification des paiements en attente ; écran Diamants ; ajustements admin journalisés | 🔴 Difficile (sensible) |
| 5 | **Fil Reels, social, notifications, Super Admin** | Likes, commentaires, favoris, abonnements, signalements, compteurs sécurisés, trending par Cron, notifications créées par le serveur, parrainage, campagnes planifiées, tableau Super Admin (utilisateurs, finances, modération), auto-publication Meta réservée aux admins | 🟠 Moyenne à difficile |
| 6 | **PWA, vitesse, tests finaux** | Manifest et icônes ré-hébergés, service worker adapté, installation sur Android/iPhone, vidéos compressées et miniatures, test sur connexion lente (3G), interface FR + **wolof**, tests de bout en bout, checklist de bascule (export final Base44, mise en production, paiements en mode `live`) | 🟠 Moyenne |

**Prochaine étape proposée : la phase 1.** Je n'y touche pas avant votre accord.
