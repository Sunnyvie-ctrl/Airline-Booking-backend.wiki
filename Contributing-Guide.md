<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Contributing Guide</h1><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Thank you for your interest in contributing to the KORNN Airline Backend project! This guide will help you get started.</p><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Table of Contents</h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><a href="#getting-started">Getting Started</a></li><li><a href="#development-setup">Development Setup</a></li><li><a href="#git-workflow">Git Workflow</a></li><li><a href="#branch-naming-convention">Branch Naming Convention</a></li><li><a href="#commit-message-format">Commit Message Format</a></li><li><a href="#pull-request-process">Pull Request Process</a></li><li><a href="#code-review-guidelines">Code Review Guidelines</a></li><li><a href="#coding-standards">Coding Standards</a></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Getting Started</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Prerequisites</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Before contributing, make sure you have:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Java 21</strong><span class="Apple-converted-space"> </span>or higher installed</li><li><strong>Maven</strong><span class="Apple-converted-space"> </span>installed</li><li><strong>MySQL</strong><span class="Apple-converted-space"> </span>database running</li><li><strong>Git</strong><span class="Apple-converted-space"> </span>installed</li><li>An IDE (IntelliJ IDEA recommended)</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Fork and Clone</h3><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Fork</strong><span class="Apple-converted-space"> </span>the repository on GitHub</li><li><strong>Clone</strong><span class="Apple-converted-space"> </span>your fork locally:<pre><code class="language-bash">git clone https://github.com/YOUR-USERNAME/Airline-Booking-backend.gitcd Airline-Booking-backend
</code></pre></li><li><strong>Add upstream</strong><span class="Apple-converted-space"> </span>remote:<pre><code class="language-bash">git remote add upstream https://github.com/Sunnyvie-ctrl/Airline-Booking-backend.git
</code></pre></li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Development Setup</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">1. Configure Database</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Create a MySQL database:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-sql">CREATE DATABASE kornn_airline;
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">2. Configure Application Properties</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Create<span class="Apple-converted-space"> </span><code>src/main/resources/application-local.properties</code>:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-properties">spring.datasource.url=jdbc:mysql://localhost:3306/kornn_airline
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
</code></pre><blockquote style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><p>⚠️<span class="Apple-converted-space"> </span><strong>Never commit credentials!</strong><span class="Apple-converted-space"> </span>The<span class="Apple-converted-space"> </span><code>.gitignore</code><span class="Apple-converted-space"> </span>excludes<span class="Apple-converted-space"> </span><code>application-local.properties</code></p></blockquote><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">3. Build and Run</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash"># Build the project
mvn clean install

# Run the application
mvn spring-boot:run -Dspring-boot.run.profiles=local
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">4. Verify Setup</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Test the API is running:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">curl http://localhost:8084/api/v1/users
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Git Workflow</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">We use a<span class="Apple-converted-space"> </span><strong>feature branch workflow</strong><span class="Apple-converted-space"> </span>with the following branches:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>main              ← Production-ready code (protected)
  └── develop     ← Integration branch
       ├── feature/model       ← Entity classes
       ├── feature/service     ← Business logic
       └── feature/controller  ← REST endpoints
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Daily Workflow</h3><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><strong>Sync with upstream:</strong></p><pre><code class="language-bash">git checkout main
git pull upstream main
</code></pre></li><li><p><strong>Create a feature branch:</strong></p><pre><code class="language-bash">git checkout -b feature/your-feature-name
</code></pre></li><li><p><strong>Make changes and commit:</strong></p><pre><code class="language-bash">git add -p  # Stage changes interactively
git commit  # Write a descriptive message
</code></pre></li><li><p><strong>Push to your fork:</strong></p><pre><code class="language-bash">git push origin feature/your-feature-name
</code></pre></li><li><p><strong>Create a Pull Request</strong><span class="Apple-converted-space"> </span>on GitHub</p></li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Branch Naming Convention</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Use descriptive branch names with prefixes:</p>
Prefix | Purpose | Example
-- | -- | --
feature/ | New features | feature/booking-validation
bugfix/ | Bug fixes | bugfix/seat-count-error
hotfix/ | Urgent production fixes | hotfix/login-crash
refactor/ | Code refactoring | refactor/service-layer
docs/ | Documentation updates | docs/api-endpoints
test/ | Adding tests | test/booking-service

<h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Examples</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Good commits:</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>feat(booking): add seat availability check

Count existing bookings with countByFlight()
Compare against flight.getNumberOfSeat()
Throw NoSeatAvailableException if full

Fixes requirement #7: booking validation
</code></pre><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>fix(client): prevent duplicate passport numbers

Add unique constraint check before saving
Return 409 Conflict if passport exists
</code></pre><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>docs(readme): update installation instructions
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Bad commits:</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>fixed bug
</code></pre><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>updated code
</code></pre><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>changes
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Pull Request Process</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Before Submitting</h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>[ ] Code compiles without errors (<code>mvn clean compile</code>)</li><li>[ ] All tests pass (<code>mvn test</code>)</li><li>[ ] Code follows project coding standards</li><li>[ ] Commit messages follow the format</li><li>[ ] Branch is up-to-date with<span class="Apple-converted-space"> </span><code>main</code></li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Creating a Pull Request</h3><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Go to the repository on GitHub</li><li>Click<span class="Apple-converted-space"> </span><strong>"New Pull Request"</strong></li><li>Select your feature branch</li><li>Fill out the PR template:</li></ol><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-markdown">## Description
Brief description of changes

## Type of Change
- [ ] New feature
- [ ] Bug fix
- [ ] Documentation update
- [ ] Refactoring

## How Has This Been Tested?
Describe testing steps

## Checklist
- [ ] Code compiles without errors
- [ ] Tests pass
- [ ] Documentation updated (if needed)
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">After Submitting</h3><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Wait for code review</li><li>Address any feedback</li><li>Once approved, a maintainer will merge your PR</li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Code Review Guidelines</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">For Authors</h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Keep PRs small and focused (one feature/fix per PR)</li><li>Respond to feedback promptly</li><li>Be open to suggestions</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">For Reviewers</h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Be constructive and respectful</li><li>Explain the "why" behind suggestions</li><li>Approve when satisfied, request changes if needed</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">What We Look For</h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Correctness:</strong><span class="Apple-converted-space"> </span>Does the code work as intended?</li><li><strong>Readability:</strong><span class="Apple-converted-space"> </span>Is the code easy to understand?</li><li><strong>Consistency:</strong><span class="Apple-converted-space"> </span>Does it follow project conventions?</li><li><strong>Testing:</strong><span class="Apple-converted-space"> </span>Are there appropriate tests?</li><li><strong>Documentation:</strong><span class="Apple-converted-space"> </span>Are complex parts documented?</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Coding Standards</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Java Conventions</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-java">// Class names: PascalCase
public class BookingService { }

// Method names: camelCase
public void createBooking() { }

// Constants: UPPER_SNAKE_CASE
public static final int MAX_SEATS = 300;

// Variables: camelCase
int seatCount = 0;
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Project Structure</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>src/main/java/com/kornn/airline/
├── model/          # Entity classes (@Entity)
├── repository/     # Data access (@Repository)
├── service/        # Business logic (@Service)
├── controller/     # REST endpoints (@RestController)
├── dto/            # Data Transfer Objects
└── exception/      # Custom exceptions
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Best Practices</h3><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Use dependency injection</strong><span class="Apple-converted-space"> </span>- Constructor injection preferred</li><li><strong>Write meaningful comments</strong><span class="Apple-converted-space"> </span>- Explain "why", not "what"</li><li><strong>Handle exceptions properly</strong><span class="Apple-converted-space"> </span>- Use custom exceptions</li><li><strong>Keep methods short</strong><span class="Apple-converted-space"> </span>- Single responsibility</li><li><strong>Use DTOs for API requests/responses</strong><span class="Apple-converted-space"> </span>- Don't expose entities directly</li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Questions?</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">If you have questions about contributing:</p><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Check existing<span class="Apple-converted-space"> </span><a href="https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/issues">Issues</a></li><li>Open a new issue with the<span class="Apple-converted-space"> </span><code>question</code><span class="Apple-converted-space"> </span>label</li><li>Contact the maintainers</li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Thank you for contributing! 🎉</strong></p># Contributing Guide

Thank you for your interest in contributing to the KORNN Airline Backend project! This guide will help you get started.

## Table of Contents

- [[Getting Started](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#getting-started)](#getting-started)
- [[Development Setup](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#development-setup)](#development-setup)
- [[Git Workflow](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#git-workflow)](#git-workflow)
- [[Branch Naming Convention](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#branch-naming-convention)](#branch-naming-convention)
- [[Commit Message Format](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#commit-message-format)](#commit-message-format)
- [[Pull Request Process](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#pull-request-process)](#pull-request-process)
- [[Code Review Guidelines](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#code-review-guidelines)](#code-review-guidelines)
- [[Coding Standards](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/wiki/_new#coding-standards)](#coding-standards)

---

## Getting Started

### Prerequisites

Before contributing, make sure you have:

- **Java 21** or higher installed
- **Maven** installed
- **MySQL** database running
- **Git** installed
- An IDE (IntelliJ IDEA recommended)

### Fork and Clone

1. **Fork** the repository on GitHub
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/Airline-Booking-backend.git

   cd Airline-Booking-backend
   ```
3. **Add upstream** remote:
   ```bash
   git remote add upstream https://github.com/Sunnyvie-ctrl/Airline-Booking-backend.git
   ```

---

## Development Setup

### 1. Configure Database

Create a MySQL database:
```sql
CREATE DATABASE kornn_airline;
```

### 2. Configure Application Properties

Create `src/main/resources/application-local.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/kornn_airline
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```

> ⚠️ **Never commit credentials!** The `.gitignore` excludes `application-local.properties`

### 3. Build and Run

```bash
# Build the project
mvn clean install

# Run the application
mvn spring-boot:run -Dspring-boot.run.profiles=local
```

### 4. Verify Setup

Test the API is running:
```bash
curl http://localhost:8084/api/v1/users
```

---

## Git Workflow

We use a **feature branch workflow** with the following branches:

```
main              ← Production-ready code (protected)
  └── develop     ← Integration branch
       ├── feature/model       ← Entity classes
       ├── feature/service     ← Business logic
       └── feature/controller  ← REST endpoints
```

### Daily Workflow

1. **Sync with upstream:**
   ```bash
   git checkout main
   git pull upstream main
   ```

2. **Create a feature branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make changes and commit:**
   ```bash
   git add -p  # Stage changes interactively
   git commit  # Write a descriptive message
   ```

4. **Push to your fork:**
   ```bash
   git push origin feature/your-feature-name
   ```

5. **Create a Pull Request** on GitHub

---

## Branch Naming Convention

Use descriptive branch names with prefixes:

| Prefix | Purpose | Example |
|--------|---------|---------|
| `feature/` | New features | `feature/booking-validation` |
| `bugfix/` | Bug fixes | `bugfix/seat-count-error` |
| `hotfix/` | Urgent production fixes | `hotfix/login-crash` |
| `refactor/` | Code refactoring | `refactor/service-layer` |
| `docs/` | Documentation updates | `docs/api-endpoints` |
| `test/` | Adding tests | `test/booking-service` |

**Examples:**
- ✅ `feature/miles-reward-system`
- ✅ `bugfix/duplicate-booking-check`
- ❌ `my-changes`
- ❌ `fix`

---

## Commit Message Format

We follow the **Conventional Commits** format:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Types

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |
| `style` | Code style (formatting, semicolons) |
| `refactor` | Code refactoring |
| `test` | Adding or updating tests |
| `chore` | Maintenance tasks |

### Examples

**Good commits:**
```
feat(booking): add seat availability check

Count existing bookings with countByFlight()
Compare against flight.getNumberOfSeat()
Throw NoSeatAvailableException if full

Fixes requirement #7: booking validation
```

```
fix(client): prevent duplicate passport numbers

Add unique constraint check before saving
Return 409 Conflict if passport exists
```

```
docs(readme): update installation instructions
```

**Bad commits:**
```
fixed bug
```
```
updated code
```
```
changes
```

---

## Pull Request Process

### Before Submitting

- [ ] Code compiles without errors (`mvn clean compile`)
- [ ] All tests pass (`mvn test`)
- [ ] Code follows project coding standards
- [ ] Commit messages follow the format
- [ ] Branch is up-to-date with `main`

### Creating a Pull Request

1. Go to the repository on GitHub
2. Click **"New Pull Request"**
3. Select your feature branch
4. Fill out the PR template:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] New feature
- [ ] Bug fix
- [ ] Documentation update
- [ ] Refactoring

## How Has This Been Tested?
Describe testing steps

## Checklist
- [ ] Code compiles without errors
- [ ] Tests pass
- [ ] Documentation updated (if needed)
```

### After Submitting

1. Wait for code review
2. Address any feedback
3. Once approved, a maintainer will merge your PR

---

## Code Review Guidelines

### For Authors

- Keep PRs small and focused (one feature/fix per PR)
- Respond to feedback promptly
- Be open to suggestions

### For Reviewers

- Be constructive and respectful
- Explain the "why" behind suggestions
- Approve when satisfied, request changes if needed

### What We Look For

- **Correctness:** Does the code work as intended?
- **Readability:** Is the code easy to understand?
- **Consistency:** Does it follow project conventions?
- **Testing:** Are there appropriate tests?
- **Documentation:** Are complex parts documented?

---

## Coding Standards

### Java Conventions

```java
// Class names: PascalCase
public class BookingService { }

// Method names: camelCase
public void createBooking() { }

// Constants: UPPER_SNAKE_CASE
public static final int MAX_SEATS = 300;

// Variables: camelCase
int seatCount = 0;
```

### Project Structure

```
src/main/java/com/kornn/airline/
├── model/          # Entity classes (@Entity)
├── repository/     # Data access (@Repository)
├── service/        # Business logic (@Service)
├── controller/     # REST endpoints (@RestController)
├── dto/            # Data Transfer Objects
└── exception/      # Custom exceptions
```

### Best Practices

1. **Use dependency injection** - Constructor injection preferred
2. **Write meaningful comments** - Explain "why", not "what"
3. **Handle exceptions properly** - Use custom exceptions
4. **Keep methods short** - Single responsibility
5. **Use DTOs for API requests/responses** - Don't expose entities directly

---

## Questions?

If you have questions about contributing:

1. Check existing [[Issues](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/issues)](https://github.com/Sunnyvie-ctrl/Airline-Booking-backend/issues)
2. Open a new issue with the `question` label
3. Contact the maintainers

---

**Thank you for contributing! 🎉**