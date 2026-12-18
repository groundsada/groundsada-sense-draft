# frozen_string_literal: true

require "rake"
require "yaml"

SITE_DIRECTORY = "_site"

def effective_baseurl
  config = YAML.safe_load(File.read("_config.yml")) || {}
  ENV.fetch("JEKYLL_BASEURL", config["baseurl"].to_s).strip.sub(%r{/\z}, "")
end

namespace :site do
  desc "Build the production Jekyll site"
  task :build do
    command = ["bundle", "exec", "jekyll", "build", "--trace"]
    baseurl = effective_baseurl
    command.concat(["--baseurl", baseurl]) unless baseurl.empty?
    sh({ "JEKYLL_ENV" => ENV.fetch("JEKYLL_ENV", "production") }, *command)
  end

  desc "Validate rendered internal links, images, and scripts"
  task links: :build do
    sh "bundle", "exec", "ruby", "scripts/validate-internal-links.rb", SITE_DIRECTORY
    baseurl = effective_baseurl
    proofer_args = [
      "bundle", "exec", "htmlproofer", SITE_DIRECTORY,
      "--disable-external", "--checks", "Links,Scripts", "--allow-missing-href",
      "--ignore-urls", "http://www.freertr.org/"
    ]
    unless baseurl.empty?
      escaped = Regexp.escape(baseurl)
      proofer_args.concat(["--swap-urls", "^#{escaped}/:/,^#{escaped}$:/"])
    end
    # freertr.org serves no HTTPS (port 443 closed), so exempt it from enforce_https.
    sh(*proofer_args)
  end

  desc "Validate shared accessibility and required-route contracts"
  task structure: :build do
    sh "bundle", "exec", "ruby", "scripts/validate-site-build.rb", SITE_DIRECTORY
  end

  desc "Validate canonical, social, crawl, and structured SEO metadata"
  task seo: :build do
    sh "bundle", "exec", "ruby", "scripts/validate-seo.rb", SITE_DIRECTORY
  end

  desc "Build and run every site validation"
  task check: %i[links structure seo]
end

task default: "site:check"
