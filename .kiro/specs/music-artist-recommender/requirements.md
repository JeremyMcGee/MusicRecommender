# Requirements Document

## Introduction

A command-line application that connects to a Jellyfin media server, accepts two or three seed tracks provided by the user, extracts the genre tags from those tracks' metadata, and recommends other artists in the Jellyfin library whose music shares those genres. The application runs interactively from the terminal and presents ranked suggestions based on genre overlap.

## Glossary

- **Application**: The MusicRecommender .NET console application.
- **Jellyfin_Client**: The component responsible for communicating with the Jellyfin HTTP API.
- **Jellyfin_Server**: The user's self-hosted Jellyfin media server instance.
- **Seed_Track**: A track title (and optionally artist name) provided by the user as a starting point for recommendations.
- **Genre_Tag**: A genre string stored in a track's metadata within Jellyfin.
- **Seed_Genres**: The union of all Genre_Tags extracted from the Seed_Tracks.
- **Candidate_Artist**: An artist in the Jellyfin library who is not the artist of any Seed_Track.
- **Recommendation**: A Candidate_Artist ranked by how many of their tracks share genres with the Seed_Genres.
- **Relevance_Score**: The count of distinct Seed_Genres matched by a Candidate_Artist's tracks.
- **Output_Formatter**: The component that formats and renders recommendations to the console.

## Requirements

### Requirement 1: Jellyfin Server Configuration

**User Story:** As a user, I want to configure the connection to my Jellyfin server, so that the application can access my music library.

#### Acceptance Criteria

1. THE Application SHALL accept a Jellyfin server URL via the `--server <url>` command-line argument.
2. WHERE `--server` is not provided, THE Application SHALL read the server URL from an environment variable named `JELLYFIN_URL`.
3. THE Application SHALL accept a Jellyfin API key via the `--api-key <key>` command-line argument.
4. WHERE `--api-key` is not provided, THE Application SHALL read the API key from an environment variable named `JELLYFIN_API_KEY`.
5. WHEN neither the argument nor the environment variable is present for the server URL or API key, THE Application SHALL display a descriptive error message and exit with a non-zero exit code.
6. WHEN the Jellyfin_Client cannot reach the server at the configured URL, THE Application SHALL display a connectivity error message and exit with a non-zero exit code.

---

### Requirement 2: Seed Track Input

**User Story:** As a user, I want to provide two or three tracks as seeds, so that the application can base recommendations on music I already know I like.

#### Acceptance Criteria

1. THE Application SHALL accept between 2 and 3 seed track names via the `--tracks "<title>"` argument, which may be repeated (e.g. `--tracks "Song A" --tracks "Song B"`).
2. WHERE `--tracks` arguments are not provided, THE Application SHALL prompt the user interactively to enter between 2 and 3 track titles, one per prompt.
3. WHEN fewer than 2 track titles are provided (via arguments or interactively), THE Application SHALL display an error message and exit with a non-zero exit code.
4. WHEN more than 3 track titles are provided, THE Application SHALL display an error message and exit with a non-zero exit code.
5. THE Jellyfin_Client SHALL search the Jellyfin library for each provided track title using a case-insensitive match.
6. WHEN a provided track title matches no track in the Jellyfin library, THE Application SHALL display a warning naming the unmatched title and continue with the remaining matched tracks, provided at least 2 tracks are still matched.
7. WHEN fewer than 2 seed tracks can be matched in the Jellyfin library, THE Application SHALL display an error message and exit with a non-zero exit code.

---

### Requirement 3: Genre Extraction

**User Story:** As a user, I want the application to use the genre tags of my seed tracks to understand my taste, so that recommendations are musically relevant.

#### Acceptance Criteria

1. FOR EACH matched Seed_Track, THE Jellyfin_Client SHALL retrieve the Genre_Tags stored in that track's Jellyfin metadata.
2. THE Application SHALL compute the Seed_Genres as the union of all Genre_Tags across all matched Seed_Tracks, de-duplicated using case-insensitive comparison.
3. WHEN a matched Seed_Track has no Genre_Tags in its Jellyfin metadata, THE Application SHALL display a warning for that track and continue.
4. WHEN the Seed_Genres set is empty after processing all matched Seed_Tracks, THE Application SHALL display an error message indicating no genre data was found and exit with a non-zero exit code.

---

### Requirement 4: Candidate Artist Discovery

**User Story:** As a user, I want the application to search my entire Jellyfin library for artists whose music matches my seed genres, so that recommendations come from music I already own.

#### Acceptance Criteria

1. THE Jellyfin_Client SHALL retrieve all artists from the Jellyfin music library.
2. THE Application SHALL exclude from candidates any artist whose name matches the artist of any Seed_Track (case-insensitive).
3. FOR EACH Candidate_Artist, THE Jellyfin_Client SHALL retrieve the Genre_Tags associated with that artist's tracks in Jellyfin.
4. THE Application SHALL compute the Relevance_Score for each Candidate_Artist as the count of distinct Seed_Genres that appear in that artist's Genre_Tags.
5. THE Application SHALL exclude any Candidate_Artist whose Relevance_Score is zero.

---

### Requirement 5: Recommendation Ranking and Output

**User Story:** As a user, I want to see recommended artists ranked by genre relevance, so that the most relevant suggestions appear first.

#### Acceptance Criteria

1. THE Application SHALL rank Recommendations in descending order of Relevance_Score.
2. THE Application SHALL return a maximum of 20 Recommendations by default.
3. WHERE the user specifies a `--count <n>` argument, THE Application SHALL return at most `n` Recommendations, where `n` is a positive integer between 1 and 100 inclusive.
4. THE Output_Formatter SHALL display each Recommendation on a separate line showing the artist name, Relevance_Score, and the matching genre names.
5. WHEN no Recommendations are produced, THE Output_Formatter SHALL display a message indicating no matching artists were found in the library.

---

### Requirement 6: User Feedback During Processing

**User Story:** As a user, I want to see progress information while the application is working, so that I know it hasn't stalled.

#### Acceptance Criteria

1. THE Application SHALL display a status message when connecting to the Jellyfin server.
2. THE Application SHALL display a status message when resolving each Seed_Track.
3. THE Application SHALL display a status message when scanning Candidate_Artists.
4. All status messages SHALL be written to standard output and SHALL NOT interfere with the final recommendations output.
