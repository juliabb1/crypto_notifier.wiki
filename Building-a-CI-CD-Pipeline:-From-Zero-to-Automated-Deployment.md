<!-- wp:heading -->
<h2 class="wp-block-heading">Building a CI/CD Pipeline: From Zero to Automated Deployment</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>One of the most rewarding parts of developing CryptoNotfiier has been setting up a fully automated CI/CD Pipeline. The goal was to ensure that every change to the codebase is tested, built, and deployed automatically, with as little manual work as possible. The following CI/CD Pipeline covers following process:</p>
<!-- /wp:paragraph -->

<!-- wp:list {"ordered":true} -->
<ol class="wp-block-list"><!-- wp:list-item -->
<li>Developers push code to the central repository</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Unit and integration tests run automatically</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>A multi-arch Docker image is built and pushed to a Container Registry</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>The Raspberry Pi production server pulls the latest image and restarts the containers</li>
<!-- /wp:list-item --></ol>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>This post walks through the entire setup process, from tool selection to deployment on a Raspberry Pi production server, and concludes with the main learnings we gained along the way.</p>
<!-- /wp:paragraph -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Step 1: Choosing the CI/CD Stack</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>To keep things simple, reliable and cheap, we built the pipeline entirely around GitHub Actions and GitHub Container Registry (GHCR). The complete setup consists of these components:</p>
<!-- /wp:paragraph -->

<!-- wp:table -->
<figure class="wp-block-table"><table class="has-fixed-layout"><thead><tr><th>Component</th><th>Tool</th><th>Purpose</th></tr></thead><tbody><tr><td>Source Control</td><td>GitHub</td><td>Version control and workflow automation</td></tr><tr><td>CI/CD Tool</td><td>GitHub Actions</td><td>Runs builds, tests, and deployments</td></tr><tr><td>Monitoring</td><td>GitHub Actions</td><td>Build and deployment feedback</td></tr><tr><td>Secrets Management</td><td>GitHub Secrets</td><td>Secure storage for credentials</td></tr><tr><td>Container Registry</td><td>GitHub Container Registry GHCR</td><td>Stores and distributes Docker images</td></tr><tr><td>Tests</td><td>pytest</td><td>Framework to write tests</td></tr><tr><td>Dockerfile</td><td>Docker</td><td>Defines how the application environment and dependencies are built into a reproducible container image</td></tr><tr><td>Docker Compose</td><td>Docker</td><td>Defines how docker containers (services) interact and run together in a consistent environment</td></tr><tr><td>Production System</td><td>Raspberry Pi</td><td>Target System of deployments</td></tr></tbody></table></figure>
<!-- /wp:table -->

<!-- wp:separator -->
<hr class="wp-block-separator has-alpha-channel-opacity"/>
<!-- /wp:separator -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Step 2: Continuous Integration - Building and Testing</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The pipeline is triggered on every push to the <code>main</code> branch. It starts by running automated tests to verify that the code is ready for production.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":4} -->
<h4 class="wp-block-heading">Unit Tests</h4>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Unit tests are run on GitHub-hosted runners using:</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><code>python -m pytest tests/unit -v</code></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Using <code>python -m pytest</code> ensures that the current directory is automatically added to <code>sys.path</code>, avoiding import errors between modules.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":4} -->
<h4 class="wp-block-heading">Integration Tests with Docker Compose</h4>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Integration tests validate how the app interacts with its database or other components. GitHub Actions starts a temporary test environment using Docker Compose. This Docker Compose file sets up a test environment with two services: a Python app container that runs the Crypto Notifier code, and a MySQL 8.1 database container. Health checks ensure that the app starts only after the database is ready. </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Following commands build and start the containers using the .env.test configuration, then execute the integration tests inside the running application container.</p>
<!-- /wp:paragraph -->

<!-- wp:code -->
<pre class="wp-block-code"><code><code>docker compose -f docker-compose.test.yml --env-file .env.test up -d --build
docker exec crypto_notifier_app_test python -m pytest tests/integration -v</code></code></pre>
<!-- /wp:code -->

<!-- wp:paragraph -->
<p>After the tests complete, the environment is torn down:</p>
<!-- /wp:paragraph -->

<!-- wp:preformatted -->
<pre class="wp-block-preformatted">docker compose -f docker-compose.test.yml down -v</pre>
<!-- /wp:preformatted -->

<!-- wp:paragraph -->
<p>Overall, this setup provides an isolated integration testing environment where the app and database run together under realistic conditions. This approach keeps test environments short-lived, so that each run starts clean, ensuring no side effects or leftover data. </p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Step 3: Building and Publishing Multi-Architecture Docker Images</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>CryptoNotifier runs on both local x86 machines and Raspberry Pi devices (ARM).<br>To support both architectures, we use Docker’s Buildx feature to create multi-architecture images:</p>
<!-- /wp:paragraph -->

<!-- wp:preformatted -->
<pre class="wp-block-preformatted">docker buildx create --use<br>docker buildx build \<br>  --platform linux/amd64,linux/arm64 \<br>  -t ghcr.io/juliabb1/crypto_notifier:latest \<br>  --push .</pre>
<!-- /wp:preformatted -->

<!-- wp:paragraph -->
<p>The built image is published to GitHub Container Registry, authenticated via a Personal Access Token (PAT) with the following scopes:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li><code>write:packages</code> → to push new images</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><code>read:packages</code> → to pull images on the Raspberry Pi</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><code>delete:packages</code> → optional cleanup</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>This token is stored as <code>GHCR_TOKEN</code> in GitHub Secrets and used during the CI build process for authentication.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Step 4: Continuous Deployment - Raspberry Pi</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>The production environment runs on a Raspberry Pi, which acts as the deployment target. To enable secure, automated deployments, the pipeline connects to the Pi via SSH using a dedicated <code>deployer</code> user.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":4} -->
<h4 class="wp-block-heading">Raspberry Pi Setup</h4>
<!-- /wp:heading -->

<!-- wp:list {"ordered":true} -->
<ol class="wp-block-list"><!-- wp:list-item -->
<li><strong>Enable SSH:</strong> <br><code>sudo raspi-config → Interface Options → SSH → Enable</code></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Create a dedicated user:</strong> <br><code>sudo adduser deployer </code><br><code>sudo usermod -aG docker deploye</code>r</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Set up SSH key authentication:</strong><!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>Add the public key to <code>/home/deployer/.ssh/authorized_keys</code></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Apply correct permissions:<br><code>chmod 700 ~/.ssh</code> → allowes the owner to read, write and execute, while removing all permissions for others <br><code>chmod 600 ~/.ssh/authorized_keys</code> → allows the owner to read and write the file, while no one else can access it</li>
<!-- /wp:list-item --></ul>
<!-- /wp:list --></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Change SSH port and secure remote access:</strong><!-- wp:list -->
<ul class="wp-block-list"><!-- wp:list-item -->
<li>Change port in <code>/etc/ssh/sshd_config</code> from <code>22</code> to <code>2222</code></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Allow the port through your firewall:<br><code>sudo ufw allow 2222/tcp</code><br><code>sudo ufw delete allow 22/tcp</code></li>
<!-- /wp:list-item --></ul>
<!-- /wp:list --></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Restart the SSH service:<br></strong><code>sudo systemctl restart ssh</code></li>
<!-- /wp:list-item --></ol>
<!-- /wp:list -->

<!-- wp:heading {"level":4} -->
<h4 class="wp-block-heading">DynDNS Setup</h4>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>To make the Raspberry Pi reliably accessible from outside the home network, we set up Dynamic DNS using <strong>Dynv6</strong>, <strong>ddclient</strong>, and a <strong>Fritz!Box router</strong>. This ensures that even when the internet provider assigns a new IP address, our domain name always points to the correct device.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>First, we created a free Dynv6 account and registered a hostname. Dynv6 provides an API token, which allows devices to automatically update the IP address behind that hostname. On the Raspberry Pi, we installed and configured <strong>ddclient</strong>, a small background service that regularly reports the current IP to Dynv6. This keeps the hostname synchronized with our home network’s public address. </p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>Finally, we set up <strong>port forwarding</strong> so that external requests on our chosen SSH port (2222) reach the Raspberry Pi inside the local network.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Step 5: Automated Deployment with GitHub Actions</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>After the code passes all tests and the Docker image is built and pushed, GitHub Actions automatically deploys it to the Raspberry Pi. This process involves three steps:</p>
<!-- /wp:paragraph -->

<!-- wp:list {"ordered":true} -->
<ol class="wp-block-list"><!-- wp:list-item -->
<li>Copying the <code>docker-compose.prod.yml</code> file to the Pi</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Creating a <code>.env.prod</code> file with production GitHub Secrets</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Pulling the latest image and restarting the containers</li>
<!-- /wp:list-item --></ol>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p>Excerpt from the CI/CD workflow:</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p><code>name: Run deployment commands via SSH<br>uses: appleboy/ssh-action@master<br>with:<br>host: ${{ secrets.SSH_TARGET }}<br>username: ${{ secrets.SSH_USERNAME }}<br>key: ${{ secrets.SSH_PRIVATE_KEY }}<br>port: ${{ secrets.SSH_PORT }}<br>script: |<br>cd ~/crypto_notifier<br>cat &lt; .env.prod<br>ENV=PROD<br>DB_HOST=${{ secrets.DB_HOST }}<br>DB_USER=${{ secrets.DB_USER }}<br>…<br>EOF<br>docker compose -f docker-compose.prod.yml --env-file .env.prod pull<br>docker compose -f docker-compose.prod.yml --env-file .env.prod up -d</code></p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This results in a fully automated deployment, triggered immediately after a successful CI build.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":3} -->
<h3 class="wp-block-heading">Learnings and Best Practices</h3>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Building this CI/CD pipeline taught us several valuable lessons:</p>
<!-- /wp:paragraph -->

<!-- wp:list {"ordered":true} -->
<ol class="wp-block-list"><!-- wp:list-item -->
<li><strong>Test structure matters:</strong><br>Separating <code>tests/unit</code> and <code>tests/integration</code> helps developers focus on debugging errors and and maintain a clear testing strategy.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Use <code>python -m pytest</code>:</strong><br>Running <code>pytest</code> as a module ensures that the correct Python interpreter is used and the project directory is properly added to <code>sys.path</code>.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Build once, Run on multiple platforms with multi-arch images:</strong><br>Creating multi-architecture Docker builds ensures that the same image can run on different platforms like x86 and ARM without modification guaranteeing that the image tested in CI is identical to the one deployed on devices like Raspberry Pi.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Isolate environments and use environment-specific secrets:</strong><br>Defining separate secrets for staging and production in Github Secrets improves security by ensuring that sensitive credentials are only accessible where needed.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Set up Protected Branches</strong>:<br>Direct pushes to the <code>main</code> branch are blocked in our set up. Every change needs to pass a code review first. This guarantees that only verified code is deployed.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Run Unit Tests on GitHub Runner First:</strong><br>We execute unit tests directly on the GitHub hosted Runner before starting the full Docker-based integration environment. This approach speeds up feedback for common code errors.</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li><strong>Keep test environments clean:</strong><br>Always removing containers after tests prevents inconsistent states caused by leftover data or network conflicts. This makes test results more reliable and ensures that every run starts from a reproducible state.</li>
<!-- /wp:list-item --></ol>
<!-- /wp:list -->

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->