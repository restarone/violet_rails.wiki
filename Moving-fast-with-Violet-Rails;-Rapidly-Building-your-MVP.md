# shipping HTML page
Click the root page and Copy paste the following HTML and hit update
``` html
<p><title>The Violet Rails Hackathon</title>
</p>
<style>
        body {
            font-family: "Helvetica Neue", Arial, sans-serif;
        }
        .hero {
            background: #4a2cff;
            color: #fff;
            padding: 120px 0;
            text-align: center;
        }
        .section-title {
            font-weight: 700;
            margin-bottom: 30px;
            text-align: center;
        }
        .judge-img {
            width: 100%;
            border-radius: 8px;
        }
        .footer {
            background: #f8f9fa;
            padding: 30px 0;
            text-align: center;
            margin-top: 60px;
        }
</style>
<!-- HERO SECTION -->
<section class="hero">
<div class="container">
	<h1 class="display-4">The Violet Rails Hackathon</h1>
	<p class="lead">Aligning Ambition with the Public Good
	</p>
	<p>December 13–14, 2025 • Global • Registration Deadline - December 8th
	</p>
	<a href="/register" class="btn btn-light btn-lg mt-3">Register now</a>
</div>
</section>
<!-- SPONSORS -->
<section class="py-5">
<div class="container">
	<h2 class="section-title">Sponsored By</h2>
	<div class="row justify-content-center text-center">
		<div class="col-md-4">
			<img src="{{ cms:file_link 1 }}" class="img-fluid mb-3" alt="Restarone Cloud">
			<p><strong>Cloud Hosting Sponsored by Restarone Cloud</strong>
			</p>
		</div>
		<div class="col-md-4">
			<img src="{{ cms:file_link 2 }}" class="img-fluid mb-3" alt="Restarone Solutions">
			<p><strong>Prize Pool Sponsored by Restarone Solutions</strong>
			</p>
		</div>
	</div>
</div>
</section>
<!-- ABOUT THE HACKATHON -->
<section class="py-5 bg-light">
<div class="container">
	<h2 class="section-title">Build with Purpose</h2>
	<div class="row">
		<div class="col-md-6">
			<p>
				Participants—working individually or in teams—will build using <strong>Violet Rails</strong> 
                    to solve one of the following problem statements:
			</p>
			<ul>
				<li>AI for Empowering Humanity</li>
				<li>Democratizing Product Development</li>
				<li>Lowering Barriers to Entry</li>
			</ul>
			<p>
				This hackathon focuses on aligning technological ambition with real public good outcomes, 
                    leveraging open tooling and modern frameworks.
			</p>
		</div>
		<div class="col-md-6">
			<img src="{{ cms:file_link 3 }}" class="img-fluid" alt="Violet Rails">
		</div>
	</div>
</div>
</section>
<!-- PRIZES -->
<section class="py-5">
<div class="container">
	<h2 class="section-title">Prizes</h2>
	<div class="row">
		<div class="col-md-4 text-center">
			<img src="{{ cms:file_link 4 }}" class="img-fluid mb-3" alt="Cash Prize">
			<h4>Top Prize</h4>
			<p><strong>$2000 CAD</strong>
			</p>
		</div>
		<div class="col-md-4 text-center">
			<img src="{{ cms:file_link 5 }}" class="img-fluid mb-3" alt="MacBook">
			<h4>Runner-Up Prizes</h4>
			<p>MacBooks
			</p>
		</div>
		<div class="col-md-4 text-center">
			<img src="{{ cms:file_link 6 }}" class="img-fluid mb-3" alt="Mechanical Keyboard">
			<p>Mechanical Keyboards & Raspberry Pi’s
			</p>
		</div>
	</div>
</div>
</section>
<!-- ITINERARY -->
<section class="py-5 bg-light">
<div class="container">
	<h2 class="section-title">Itinerary</h2>
	<ul class="list-group list-group-flush">
		<li class="list-group-item"><strong>When:</strong> Weekend of December 13th–14th, 2025</li>
		<li class="list-group-item"><strong>Registration Opens:</strong> December 8th, 2025</li>
		<li class="list-group-item"><strong>Who Can Join:</strong> Open to everyone globally</li>
		<li class="list-group-item"><strong>Symposium:</strong> End of day on December 14th</li>
		<li class="list-group-item"><strong>Winners Announced:</strong> December 15th, 2025</li>
	</ul>
</div>
</section>
<!-- JUDGES -->
<section class="py-5">
<div class="container">
	<h2 class="section-title">Judges</h2>
	<div class="row">
		<div class="col-md-4 text-center">
			<img src="{{ cms:file_link 8 }}" class="judge-img mb-3" alt="Jai Bhagat">
			<h5>Jai Bhagat</h5>
		</div>
		<div class="col-md-4 text-center">
			<img src="{{ cms:file_link 9 }}" class="judge-img mb-3" alt="Jeremy Tregunna">
			<h5>Jeremy Tregunna</h5>
		</div>
		<div class="col-md-4 text-center">
			<img src="{{ cms:file_link 10 }}" class="judge-img mb-3" alt="John Vandivier">
			<h5>John Vandivier</h5>
		</div>
	</div>
</div>
</section>
<!-- MENTORING -->
<section class="py-5 bg-light">
<div class="container">
	<h2 class="section-title">Mentoring & Support</h2>
	<div class="row justify-content-center text-center">
		<div class="col-md-6">
			<img src="{{ cms:file_link 7 }}" class="img-fluid rounded mb-3" alt="Don Restarone">
			<h4>Mentoring by Don Restarone</h4>
			<p>Guidance throughout the hackathon from the creator behind Violet Rails.
			</p>
		</div>
	</div>
</div>
</section><section class="hero">
<div class="container">
	<h1 class="display-4">The Violet Rails Hackathon</h1>
	<p class="lead">Aligning Ambition with the Public Good
	</p>
	<p>December 13–14, 2025 • Global • Registration Deadline - December 8th
	</p>
	<a href="/register" class="btn btn-light btn-lg mt-3">Register now</a>
</div></section>
<!-- FOOTER -->
<footer class="footer">
<p>© 2025 The Violet Rails Hackathon — Powered by Violet Rails & Restarone Cloud, presented by Restarone Solutions
</p>
</footer>
```

# adding a form
 API > New Namespace > Create Namespace

After creating the namespace, create a new page called 'register' copy paste the following code, note the special token that renders the form

``` html
<p><title>The Violet Rails Hackathon</title>
</p>
<style>
        body {
            font-family: "Helvetica Neue", Arial, sans-serif;
        }
        .hero {
            background: #4a2cff;
            color: #fff;
            padding: 120px 0;
            text-align: center;
        }
        .section-title {
            font-weight: 700;
            margin-bottom: 30px;
            text-align: center;
        }
        .judge-img {
            width: 100%;
            border-radius: 8px;
        }
        .footer {
            background: #f8f9fa;
            padding: 30px 0;
            text-align: center;
            margin-top: 60px;
        }
</style>
<!-- HERO SECTION -->
<section class="hero">
<div class="container">
	<h1 class="display-4">The Violet Rails Hackathon</h1>
	<p class="lead">Aligning Ambition with the Public Good
	</p>
	<p>December 13–14, 2025 • Global • Registration Form
	</p>
</div>
</section>
<!-- ABOUT THE HACKATHON -->
<section class="py-5 bg-light">
<div class="container">
	<h2 class="section-title">Register as an individual or team</h2>
	<div class="row">
		<div class="col-md-6">
			{{ cms:helper render_form, 1 }}
		</div>
		<div class="col-md-6">
			<h2 class="section-title">Build with Purpose</h2>
			<div class="row">
				<div class="col">
					<p>
						Participants—working individually or in teams—will build using <strong>Violet Rails</strong> 
                        to solve one of the following problem statements:
					</p>
					<ul>
						<li>AI for Empowering Humanity</li>
						<li>Democratizing Product Development</li>
						<li>Lowering Barriers to Entry</li>
					</ul>
					<p>
						This hackathon focuses on aligning technological ambition with real public good outcomes, 
                        leveraging open tooling and modern frameworks.
					</p>
				</div>
			</div>
		</div>
	</div>
</div>
</section>
<!-- FOOTER -->
<footer class="footer">
<p>© 2025 The Violet Rails Hackathon — Powered by Violet Rails & Restarone Cloud, presented by Restarone Solutions
</p>
</footer>
```

# performing business logic 
On your API Namespace, navigate to the Actions Editor and create a Custom Action that fires when a new resource instance is created. Here's an example Custom Action that passes data to an LLM, gets the response, puts it into an email and sends it off to a recipient: 


``` ruby

ollama_url = 'https://your-endpoint.here'
model = 'mistral'
constructed_string = 's' + 'y' + 's' + 't' + 'e' + 'm'
  
sys_prompt = "You are a helpful expert legal assistant. Analyze the following legal document and user prompt and please provide a professional and precise analysis making sure to only stay within the legal sphere."
messages = [{role: constructed_string, content: sys_prompt}, {role: 'user', content: api_resource.properties['document']}, {role: 'user', content: api_resource.properties['prompt']}]
  
llm_server_response = HTTParty.post("#{ollama_url}/api/chat", headers: { "Content-Type" => 'application/json;charset=utf-8' }, body: { model: model, messages: messages, stream: false }.to_json)
  
if llm_server_response.code == 200
  result = JSON.parse(llm_server_response.body)
  review_response = ApiNamespace.find_by(slug: "contact_review_response").api_resources.create!(properties: {contract_review_request_id: api_resource.id, llm_response: result.to_s, content: result["message"]["content"]})

  subject = "Your document review"
  email_content = <<-HTML
    <div class='trix-content'>
      <div>Here is your document review;<br><br>
      </div>
      <strong>Analysis</strong>
      #{ApiAction.last.simple_format(review_response.properties['content'])}
    </div>
  HTML
  # Sending email report
  email_thread = MessageThread.create!(recipients: [api_resource.properties['email']], subject: subject)
  email_message = email_thread.messages.create!(
    content: email_content.html_safe,
  )
else
  raise("Ollama error: #{llm_server_response.body}")
end
```
