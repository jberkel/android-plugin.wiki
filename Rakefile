desc "Generate a list of contributors"
task :contributors do
  File.open('Contributors.md', 'w') do |file|
    `git --git-dir=../android-plugin/.git shortlog -nse`
        .gsub(/^\s+\d+\s+/, '')
        .split(/\n/).each do |c|
      file << " * #{c}\n"
    end
  end
end

