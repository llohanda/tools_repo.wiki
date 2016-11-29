# Manual lint removal results

<https://travis-ci.org/chocochino/tools_repo/builds/179665943>  
<https://github.com/chocochino/tools_repo/commit/02cce86dfbcdef36bae2e5b4cc0c3c5c66124423>  
Status: Green ![](https://travis-ci.org/chocochino/tools_repo.svg?branch=dnm-coala-ci-manual-fixes)

## File types

Which file types did you succeed to lint (clean)? .yml, .md

Which file types still have errors? none

Which bears still report errors? none

## Analysis

- LinkInvalidBear
  - Fixed by adding regex into configuration
  - In case of Travis CI configuration file, this was done by remove the invalid link since it was not needed anymore. This also fix error outputted by LineLengthBear

## Error log

(No errors)

# Initial findings

https://travis-ci.org/chocochino/tools_repo/builds/179638348

Status: Red ![](https://travis-ci.org/chocochino/tools_repo.svg?branch=coala-ci-v1)  
Note: Build by customize `.travis.yml` so that it would not run `coala-quickstart --ci` in building process, and instead manually insert .coafile as well.

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    | coalaBear, InvalidLinkBear, FilenameBear
| .yml  | YAMLLintBear, KeywordBear, LineLengthBear
| .md   | MarkdownBear, KeywordBear, LineLengthBear
| .py   | PEP8Bear

Which file types are not supported? none

Which file types had errors? .md, .yml, .py

## Errors

```
SUBMITTING_PATCHES.md
|  11| •••`git•push•https://gerrit-review.googlesource.com/git-repo•HEAD:refs/for/master`
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://gerrit-review.googlesource.com/git-repo (HTTP Error: 404)

SUBMITTING_PATCHES.md
| 114| ••••git•config•remote.review.url•https://gerrit-review.googlesource.com/git-repo
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://gerrit-review.googlesource.com/git-repo (HTTP Error: 404)
[WARNING][02:00:44] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

.travis.yml
|   4| ••-•docker•run•--volume=$(pwd):/app•--workdir=/app•coala/base:pre•/bin/bash•-c•"pip3•install•'git+https://github.com/jayvdb/coala-quickstart@gh_39';•coala-ci"
|    | [NORMAL] InvalidLinkBear:
|    | Broken link - unable to connect to https://github.com/jayvdb/coala-quickstart@gh_39 (HTTP Error: 404)
Executing section yaml...
[WARNING][02:00:44] Selected default action 'ShowPatchAction' for bear 'LineLengthBear' is not applicable. Action not applied.
[WARNING][02:00:44] Selected default action 'ShowPatchAction' for bear 'YAMLLintBear' is not applicable. Action not applied.
[WARNING][02:00:44] Selected default action 'ShowPatchAction' for bear 'YAMLLintBear' is not applicable. Action not applied.

.travis.yml
|   4| ••-•docker•run•--volume=$(pwd):/app•--workdir=/app•coala/base:pre•/bin/bash•-c•"pip3•install•'git+https://github.com/jayvdb/coala-quickstart@gh_39';•coala-ci"
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (157 > 79)

.travis.yml
|   4| ••-•docker•run•--volume=$(pwd):/app•--workdir=/app•coala/base:pre•/bin/bash•-c•"pip3•install•'git+https://github.com/jayvdb/coala-quickstart@gh_39';•coala-ci"
|    | [MAJOR] YAMLLintBear:
|    | no new line character at the end of file (new-line-at-end-of-file)

.travis.yml
|   4| ••-•docker•run•--volume=$(pwd):/app•--workdir=/app•coala/base:pre•/bin/bash•-c•"pip3•install•'git+https://github.com/jayvdb/coala-quickstart@gh_39';•coala-ci"
|    | [MAJOR] YAMLLintBear:
|    | line too long (158 > 80 characters) (line-length)
Executing section python...
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/tests/test_git_config.py
|    |++++| /app/tests/test_git_config.py
|   3|   3| 
|   4|   4| import git_config
|   5|   5| 
|    |   6|+
|   6|   7| def fixture(*paths):
|   7|    |-  """Return a path relative to test/fixtures.
|   8|    |-  """
|   9|    |-  return os.path.join(os.path.dirname(__file__), 'fixtures', *paths)
|    |   8|+    """Return a path relative to test/fixtures.
|    |   9|+    """
|    |  10|+    return os.path.join(os.path.dirname(__file__), 'fixtures', *paths)
|    |  11|+
|  10|  12| 
|  11|  13| class GitConfigUnitTest(unittest.TestCase):
|  12|  14|   """Tests the GitConfig class.
[INFO][02:00:45] Applied 'ShowPatchAction' on 'tests/test_git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/tests/test_git_config.py
|    |++++| /app/tests/test_git_config.py
|   9|   9|   return os.path.join(os.path.dirname(__file__), 'fixtures', *paths)
|  10|  10| 
|  11|  11| class GitConfigUnitTest(unittest.TestCase):
|  12|    |-  """Tests the GitConfig class.
|  13|    |-  """
|  14|    |-  def setUp(self):
|  15|    |-    """Create a GitConfig object using the test.gitconfig fixture.
|    |  12|+    """Tests the GitConfig class.
|  16|  13|     """
|  17|    |-    config_fixture = fixture('test.gitconfig')
|  18|    |-    self.config = git_config.GitConfig(config_fixture)
|  19|  14| 
|  20|    |-  def test_GetString_with_empty_config_values(self):
|  21|    |-    """
|  22|    |-    Test config entries with no value.
|    |  15|+    def setUp(self):
|    |  16|+        """Create a GitConfig object using the test.gitconfig fixture.
|    |  17|+        """
|    |  18|+        config_fixture = fixture('test.gitconfig')
|    |  19|+        self.config = git_config.GitConfig(config_fixture)
|  23|  20| 
|  24|    |-    [section]
|  25|    |-        empty
|    |  21|+    def test_GetString_with_empty_config_values(self):
|    |  22|+        """
|    |  23|+        Test config entries with no value.
|  26|  24| 
|  27|    |-    """
|  28|    |-    val = self.config.GetString('section.empty')
|  29|    |-    self.assertEqual(val, None)
|    |  25|+        [section]
|    |  26|+            empty
|  30|  27| 
|  31|    |-  def test_GetString_with_true_value(self):
|  32|    |-    """
|  33|    |-    Test config entries with a string value.
|    |  28|+        """
|    |  29|+        val = self.config.GetString('section.empty')
|    |  30|+        self.assertEqual(val, None)
|  34|  31| 
|  35|    |-    [section]
|  36|    |-        nonempty = true
|    |  32|+    def test_GetString_with_true_value(self):
|    |  33|+        """
|    |  34|+        Test config entries with a string value.
|  37|  35| 
|  38|    |-    """
|  39|    |-    val = self.config.GetString('section.nonempty')
|  40|    |-    self.assertEqual(val, 'true')
|    |  36|+        [section]
|    |  37|+            nonempty = true
|  41|  38| 
|  42|    |-  def test_GetString_from_missing_file(self):
|  43|    |-    """
|  44|    |-    Test missing config file
|  45|    |-    """
|  46|    |-    config_fixture = fixture('not.present.gitconfig')
|  47|    |-    config = git_config.GitConfig(config_fixture)
|  48|    |-    val = config.GetString('empty')
|  49|    |-    self.assertEqual(val, None)
|    |  39|+        """
|    |  40|+        val = self.config.GetString('section.nonempty')
|    |  41|+        self.assertEqual(val, 'true')
|    |  42|+
|    |  43|+    def test_GetString_from_missing_file(self):
|    |  44|+        """
|    |  45|+        Test missing config file
|    |  46|+        """
|    |  47|+        config_fixture = fixture('not.present.gitconfig')
|    |  48|+        config = git_config.GitConfig(config_fixture)
|    |  49|+        val = config.GetString('empty')
|    |  50|+        self.assertEqual(val, None)
|  50|  51| 
|  51|  52| if __name__ == '__main__':
|  52|  53|   unittest.main()
[INFO][02:00:45] Applied 'ShowPatchAction' on 'tests/test_git_config.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/tests/test_git_config.py
|    |++++| /app/tests/test_git_config.py
|  49|  49|     self.assertEqual(val, None)
|  50|  50| 
|  51|  51| if __name__ == '__main__':
|  52|    |-  unittest.main()

[INFO][02:00:45] Applied 'ShowPatchAction' on 'tests/test_git_config.py' from 'PEP8Bear'.
|    |  52|+    unittest.main()
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/overview.py
|    |++++| /app/subcmds/overview.py
|  19|  19| 
|  20|  20| 
|  21|  21| class Overview(PagedCommand):
|  22|    |-  common = True
|  23|    |-  helpSummary = "Display overview of unmerged project branches"
|  24|    |-  helpUsage = """
|    |  22|+    common = True
|    |  23|+    helpSummary = "Display overview of unmerged project branches"
|    |  24|+    helpUsage = """
|  25|  25| %prog [--current-branch] [<project>...]
|  26|  26| """
|  27|  27|   helpDescription = """
[INFO][02:00:45] Applied 'ShowPatchAction' on 'subcmds/overview.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/overview.py
|    |++++| /app/subcmds/overview.py
|  24|  24|   helpUsage = """
|  25|  25| %prog [--current-branch] [<project>...]
|  26|  26| """
|  27|    |-  helpDescription = """
|    |  27|+    helpDescription = """
|  28|  28| The '%prog' command is used to display an overview of the projects branches,
|  29|  29| and list any local commits that have not yet been merged into the project.
|  30|  30| 
[INFO][02:00:45] Applied 'ShowPatchAction' on 'subcmds/overview.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/overview.py
|    |++++| /app/subcmds/overview.py
|  33|  33| are displayed.
|  34|  34| """
|  35|  35| 
|  36|    |-  def _Options(self, p):
|  37|    |-    p.add_option('-b', '--current-branch',
|  38|    |-                 dest="current_branch", action="store_true",
|  39|    |-                 help="Consider only checked out branches")
|    |  36|+    def _Options(self, p):
|    |  37|+        p.add_option('-b', '--current-branch',
|    |  38|+                     dest="current_branch", action="store_true",
|    |  39|+                     help="Consider only checked out branches")
|  40|  40| 
|  41|    |-  def Execute(self, opt, args):
|  42|    |-    all_branches = []
|  43|    |-    for project in self.GetProjects(args):
|  44|    |-      br = [project.GetUploadableBranch(x)
|  45|    |-            for x in project.GetBranches()]
|  46|    |-      br = [x for x in br if x]
|  47|    |-      if opt.current_branch:
|  48|    |-        br = [x for x in br if x.name == project.CurrentBranch]
|  49|    |-      all_branches.extend(br)
|    |  41|+    def Execute(self, opt, args):
|    |  42|+        all_branches = []
|    |  43|+        for project in self.GetProjects(args):
|    |  44|+            br = [project.GetUploadableBranch(x)
|    |  45|+                  for x in project.GetBranches()]
|    |  46|+            br = [x for x in br if x]
|    |  47|+            if opt.current_branch:
|    |  48|+                br = [x for x in br if x.name == project.CurrentBranch]
|    |  49|+            all_branches.extend(br)
|  50|  50| 
|  51|    |-    if not all_branches:
|  52|    |-      return
|    |  51|+        if not all_branches:
|    |  52|+            return
|  53|  53| 
|  54|    |-    class Report(Coloring):
|  55|    |-      def __init__(self, config):
|  56|    |-        Coloring.__init__(self, config, 'status')
|  57|    |-        self.project = self.printer('header', attr='bold')
|  58|    |-        self.text = self.printer('text')
|    |  54|+        class Report(Coloring):
|  59|  55| 
|  60|    |-    out = Report(all_branches[0].project.config)
|  61|    |-    out.text("Deprecated. See repo info -o.")
|  62|    |-    out.nl()
|  63|    |-    out.project('Projects Overview')
|  64|    |-    out.nl()
|    |  56|+            def __init__(self, config):
|    |  57|+                Coloring.__init__(self, config, 'status')
|    |  58|+                self.project = self.printer('header', attr='bold')
|    |  59|+                self.text = self.printer('text')
|  65|  60| 
|  66|    |-    project = None
|  67|    |-
|  68|    |-    for branch in all_branches:
|  69|    |-      if project != branch.project:
|  70|    |-        project = branch.project
|    |  61|+        out = Report(all_branches[0].project.config)
|    |  62|+        out.text("Deprecated. See repo info -o.")
|  71|  63|         out.nl()
|  72|    |-        out.project('project %s/' % project.relpath)
|    |  64|+        out.project('Projects Overview')
|  73|  65|         out.nl()
|  74|  66| 
|  75|  67|       commits = branch.commits
[INFO][02:00:45] Applied 'ShowPatchAction' on 'subcmds/overview.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/overview.py
|    |++++| /app/subcmds/overview.py
|  72|  72|         out.project('project %s/' % project.relpath)
|  73|  73|         out.nl()
|  74|  74| 
|  75|    |-      commits = branch.commits
|  76|    |-      date = branch.date
|  77|    |-      print('%s %-33s (%2d commit%s, %s)' % (
|  78|    |-            branch.name == project.CurrentBranch and '*' or ' ',
|  79|    |-            branch.name,
|  80|    |-            len(commits),
|  81|    |-            len(commits) != 1 and 's' or ' ',
|  82|    |-            date))
|  83|    |-      for commit in commits:
|  84|    |-        print('%-35s   - %s' % ('', commit))
|    |  75|+        project = None
|    |  76|+
|    |  77|+        for branch in all_branches:
|    |  78|+            if project != branch.project:
|    |  79|+                project = branch.project
|    |  80|+                out.nl()
|    |  81|+                out.project('project %s/' % project.relpath)
|    |  82|+                out.nl()
|    |  83|+
|    |  84|+            commits = branch.commits
|    |  85|+            date = branch.date
|    |  86|+            print('%s %-33s (%2d commit%s, %s)' % (
|    |  87|+                  branch.name == project.CurrentBranch and '*' or ' ',
|    |  88|+                  branch.name,
|    |  89|+                  len(commits),
|    |  90|+                  len(commits) != 1 and 's' or ' ',
|    |  91|+                  date))
|    |  92|+            for commit in commits:
|    |  93|+                print('%-35s   - %s' % ('', commit))
[INFO][02:00:45] Applied 'ShowPatchAction' on 'subcmds/overview.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/help.py
|    |++++| /app/subcmds/help.py
|  22|  22| from command import PagedCommand, MirrorSafeCommand, GitcAvailableCommand, GitcClientCommand
|  23|  23| import gitc_utils
|  24|  24| 
|    |  25|+
|  25|  26| class Help(PagedCommand, MirrorSafeCommand):
|  26|    |-  common = False
|  27|    |-  helpSummary = "Display detailed help on a command"
|  28|    |-  helpUsage = """
|    |  27|+    common = False
|    |  28|+    helpSummary = "Display detailed help on a command"
|    |  29|+    helpUsage = """
|  29|  30| %prog [--all|command]
|  30|  31| """
|  31|  32|   helpDescription = """
[INFO][02:00:45] Applied 'ShowPatchAction' on 'subcmds/help.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/help.py
|    |++++| /app/subcmds/help.py
|  28|  28|   helpUsage = """
|  29|  29| %prog [--all|command]
|  30|  30| """
|  31|    |-  helpDescription = """
|    |  31|+    helpDescription = """
|  32|  32| Displays detailed usage information about a command.
|  33|  33| """
|  34|  34| 
[INFO][02:00:45] Applied 'ShowPatchAction' on 'subcmds/help.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/help.py
|    |++++| /app/subcmds/help.py
|  32|  32| Displays detailed usage information about a command.
|  33|  33| """
|  34|  34| 
|  35|    |-  def _PrintAllCommands(self):
|  36|    |-    print('usage: repo COMMAND [ARGS]')
|  37|    |-    print('The complete list of recognized repo commands are:')
|  38|    |-    commandNames = list(sorted(self.commands))
|    |  35|+    def _PrintAllCommands(self):
|    |  36|+        print('usage: repo COMMAND [ARGS]')
|    |  37|+        print('The complete list of recognized repo commands are:')
|    |  38|+        commandNames = list(sorted(self.commands))
|  39|  39| 
|  40|    |-    maxlen = 0
|  41|    |-    for name in commandNames:
|  42|    |-      maxlen = max(maxlen, len(name))
|  43|    |-    fmt = '  %%-%ds  %%s' % maxlen
|    |  40|+        maxlen = 0
|    |  41|+        for name in commandNames:
|    |  42|+            maxlen = max(maxlen, len(name))
|    |  43|+        fmt = '  %%-%ds  %%s' % maxlen
|  44|  44| 
|  45|    |-    for name in commandNames:
|  46|    |-      command = self.commands[name]
|  47|    |-      try:
|  48|    |-        summary = command.helpSummary.strip()
|  49|    |-      except AttributeError:
|  50|    |-        summary = ''
|  51|    |-      print(fmt % (name, summary))
|  52|    |-    print("See 'repo help <command>' for more information on a "
|  53|    |-          'specific command.')
|    |  45|+        for name in commandNames:
|    |  46|+            command = self.commands[name]
|    |  47|+            try:
|    |  48|+                summary = command.helpSummary.strip()
|    |  49|+            except AttributeError:
|    |  50|+                summary = ''
|    |  51|+            print(fmt % (name, summary))
|    |  52|+        print("See 'repo help <command>' for more information on a "
|    |  53|+              'specific command.')
|  54|  54| 
|  55|    |-  def _PrintCommonCommands(self):
|  56|    |-    print('usage: repo COMMAND [ARGS]')
|  57|    |-    print('The most commonly used repo commands are:')
|    |  55|+    def _PrintCommonCommands(self):
|    |  56|+        print('usage: repo COMMAND [ARGS]')
|    |  57|+        print('The most commonly used repo commands are:')
|  58|  58| 
|  59|    |-    def gitc_supported(cmd):
|  60|    |-      if not isinstance(cmd, GitcAvailableCommand) and not isinstance(cmd, GitcClientCommand):
|  61|    |-        return True
|  62|    |-      if self.manifest.isGitcClient:
|  63|    |-        return True
|  64|    |-      if isinstance(cmd, GitcClientCommand):
|  65|    |-        return False
|  66|    |-      if gitc_utils.get_gitc_manifest_dir():
|  67|    |-        return True
|  68|    |-      return False
|    |  59|+        def gitc_supported(cmd):
|    |  60|+            if not isinstance(cmd, GitcAvailableCommand) and not isinstance(cmd, GitcClientCommand):
|    |  61|+                return True
|    |  62|+            if self.manifest.isGitcClient:
|    |  63|+                return True
|    |  64|+            if isinstance(cmd, GitcClientCommand):
|    |  65|+                return False
|    |  66|+            if gitc_utils.get_gitc_manifest_dir():
|    |  67|+                return True
|    |  68|+            return False
|  69|  69| 
|  70|    |-    commandNames = list(sorted([name
|  71|    |-                    for name, command in self.commands.items()
|  72|    |-                    if command.common and gitc_supported(command)]))
|    |  70|+        commandNames = list(sorted([name
|    |  71|+                                    for name, command in self.commands.items()
|    |  72|+                                    if command.common and gitc_supported(command)]))
|  73|  73| 
|  74|    |-    maxlen = 0
|  75|    |-    for name in commandNames:
|  76|    |-      maxlen = max(maxlen, len(name))
|  77|    |-    fmt = '  %%-%ds  %%s' % maxlen
|    |  74|+        maxlen = 0
|    |  75|+        for name in commandNames:
|    |  76|+            maxlen = max(maxlen, len(name))
|    |  77|+        fmt = '  %%-%ds  %%s' % maxlen
|  78|  78| 
|  79|    |-    for name in commandNames:
|  80|    |-      command = self.commands[name]
|  81|    |-      try:
|  82|    |-        summary = command.helpSummary.strip()
|  83|    |-      except AttributeError:
|  84|    |-        summary = ''
|  85|    |-      print(fmt % (name, summary))
|  86|    |-    print(
|  87|    |-"See 'repo help <command>' for more information on a specific command.\n"
|  88|    |-"See 'repo help --all' for a complete list of recognized commands.")
|    |  79|+        for name in commandNames:
|    |  80|+            command = self.commands[name]
|    |  81|+            try:
|    |  82|+                summary = command.helpSummary.strip()
|    |  83|+            except AttributeError:
|    |  84|+                summary = ''
|    |  85|+            print(fmt % (name, summary))
|    |  86|+        print(
|    |  87|+            "See 'repo help <command>' for more information on a specific command.\n"
|    |  88|+            "See 'repo help --all' for a complete list of recognized commands.")
|  89|  89| 
|  90|    |-  def _PrintCommandHelp(self, cmd):
|  91|    |-    class _Out(Coloring):
|  92|    |-      def __init__(self, gc):
|  93|    |-        Coloring.__init__(self, gc, 'help')
|  94|    |-        self.heading = self.printer('heading', attr='bold')
|    |  90|+    def _PrintCommandHelp(self, cmd):
|    |  91|+        class _Out(Coloring):
|  95|  92| 
|  96|    |-        self.wrap = AbstractFormatter(DumbWriter())
|    |  93|+            def __init__(self, gc):
|    |  94|+                Coloring.__init__(self, gc, 'help')
|    |  95|+                self.heading = self.printer('heading', attr='bold')
|  97|  96| 
|  98|    |-      def _PrintSection(self, heading, bodyAttr):
|  99|    |-        try:
| 100|    |-          body = getattr(cmd, bodyAttr)
| 101|    |-        except AttributeError:
| 102|    |-          return
| 103|    |-        if body == '' or body is None:
| 104|    |-          return
|    |  97|+                self.wrap = AbstractFormatter(DumbWriter())
| 105|  98| 
| 106|    |-        self.nl()
|    |  99|+            def _PrintSection(self, heading, bodyAttr):
|    | 100|+                try:
|    | 101|+                    body = getattr(cmd, bodyAttr)
|    | 102|+                except AttributeError:
|    | 103|+                    return
|    | 104|+                if body == '' or body is None:
|    | 105|+                    return
| 107| 106| 
| 108|    |-        self.heading('%s', heading)
| 109|    |-        self.nl()
|    | 107|+                self.nl()
| 110| 108| 
| 111|    |-        self.heading('%s', ''.ljust(len(heading), '-'))
| 112|    |-        self.nl()
|    | 109|+                self.heading('%s', heading)
|    | 110|+                self.nl()
| 113| 111| 
| 114|    |-        me = 'repo %s' % cmd.NAME
| 115|    |-        body = body.strip()
| 116|    |-        body = body.replace('%prog', me)
|    | 112|+                self.heading('%s', ''.ljust(len(heading), '-'))
|    | 113|+                self.nl()
| 117| 114| 
| 118|    |-        asciidoc_hdr = re.compile(r'^\n?([^\n]{1,})\n([=~-]{2,})$')
| 119|    |-        for para in body.split("\n\n"):
| 120|    |-          if para.startswith(' '):
| 121|    |-            self.write('%s', para)
| 122|    |-            self.nl()
| 123|    |-            self.nl()
| 124|    |-            continue
|    | 115|+                me = 'repo %s' % cmd.NAME
|    | 116|+                body = body.strip()
|    | 117|+                body = body.replace('%prog', me)
| 125| 118| 
| 126|    |-          m = asciidoc_hdr.match(para)
| 127|    |-          if m:
| 128|    |-            title = m.group(1)
| 129|    |-            section_type = m.group(2)
| 130|    |-            if section_type[0] in ('=', '-'):
| 131|    |-              p = self.heading
|    | 119|+                asciidoc_hdr = re.compile(r'^\n?([^\n]{1,})\n([=~-]{2,})$')
|    | 120|+                for para in body.split("\n\n"):
|    | 121|+                    if para.startswith(' '):
|    | 122|+                        self.write('%s', para)
|    | 123|+                        self.nl()
|    | 124|+                        self.nl()
|    | 125|+                        continue
|    | 126|+
|    | 127|+                    m = asciidoc_hdr.match(para)
|    | 128|+                    if m:
|    | 129|+                        title = m.group(1)
|    | 130|+                        section_type = m.group(2)
|    | 131|+                        if section_type[0] in ('=', '-'):
|    | 132|+                            p = self.heading
|    | 133|+                        else:
|    | 134|+                            def _p(fmt, *args):
|    | 135|+                                self.write('  ')
|    | 136|+                                self.heading(fmt, *args)
|    | 137|+                            p = _p
|    | 138|+
|    | 139|+                        p('%s', title)
|    | 140|+                        self.nl()
|    | 141|+                        p('%s', ''.ljust(len(title), section_type[0]))
|    | 142|+                        self.nl()
|    | 143|+                        continue
|    | 144|+
|    | 145|+                    self.wrap.add_flowing_data(para)
|    | 146|+                    self.wrap.end_paragraph(1)
|    | 147|+                self.wrap.end_paragraph(0)
|    | 148|+
|    | 149|+        out = _Out(self.manifest.globalConfig)
|    | 150|+        out._PrintSection('Summary', 'helpSummary')
|    | 151|+        cmd.OptionParser.print_help()
|    | 152|+        out._PrintSection('Description', 'helpDescription')
|    | 153|+
|    | 154|+    def _Options(self, p):
|    | 155|+        p.add_option('-a', '--all',
|    | 156|+                     dest='show_all', action='store_true',
|    | 157|+                     help='show the complete list of commands')
|    | 158|+
|    | 159|+    def Execute(self, opt, args):
|    | 160|+        if len(args) == 0:
|    | 161|+            if opt.show_all:
|    | 162|+                self._PrintAllCommands()
| 132| 163|             else:
| 133|    |-              def _p(fmt, *args):
| 134|    |-                self.write('  ')
| 135|    |-                self.heading(fmt, *args)
| 136|    |-              p = _p
|    | 164|+                self._PrintCommonCommands()
| 137| 165| 
| 138|    |-            p('%s', title)
| 139|    |-            self.nl()
| 140|    |-            p('%s', ''.ljust(len(title), section_type[0]))
| 141|    |-            self.nl()
| 142|    |-            continue
|    | 166|+        elif len(args) == 1:
|    | 167|+            name = args[0]
| 143| 168| 
| 144|    |-          self.wrap.add_flowing_data(para)
| 145|    |-          self.wrap.end_paragraph(1)
| 146|    |-        self.wrap.end_paragraph(0)
|    | 169|+            try:
|    | 170|+                cmd = self.commands[name]
|    | 171|+            except KeyError:
|    | 172|+                print("repo: '%s' is not a repo command." %
|    | 173|+                      name, file=sys.stderr)
|    | 174|+                sys.exit(1)
| 147| 175| 
| 148|    |-    out = _Out(self.manifest.globalConfig)
| 149|    |-    out._PrintSection('Summary', 'helpSummary')
| 150|    |-    cmd.OptionParser.print_help()
| 151|    |-    out._PrintSection('Description', 'helpDescription')
|    | 176|+            cmd.manifest = self.manifest
|    | 177|+            self._PrintCommandHelp(cmd)
| 152| 178| 
| 153|    |-  def _Options(self, p):
| 154|    |-    p.add_option('-a', '--all',
| 155|    |-                 dest='show_all', action='store_true',
| 156|    |-                 help='show the complete list of commands')
| 157|    |-
| 158|    |-  def Execute(self, opt, args):
| 159|    |-    if len(args) == 0:
| 160|    |-      if opt.show_all:
| 161|    |-        self._PrintAllCommands()
| 162|    |-      else:
| 163|    |-        self._PrintCommonCommands()
| 164|    |-
| 165|    |-    elif len(args) == 1:
| 166|    |-      name = args[0]
| 167|    |-
| 168|    |-      try:
| 169|    |-        cmd = self.commands[name]
| 170|    |-      except KeyError:
| 171|    |-        print("repo: '%s' is not a repo command." % name, file=sys.stderr)
| 172|    |-        sys.exit(1)
| 173|    |-
| 174|    |-      cmd.manifest = self.manifest
| 175|    |-      self._PrintCommandHelp(cmd)
| 176|    |-
| 177|    |-    else:
| 178|    |-      self._PrintCommandHelp(self)
|    | 179|+        else:
|    | 180|+            self._PrintCommandHelp(self)
[INFO][02:00:45] Applied 'ShowPatchAction' on 'subcmds/help.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/editor.py
|    |++++| /app/editor.py
|  22|  22| 
|  23|  23| from error import EditorError
|  24|  24| 
|    |  25|+
|  25|  26| class Editor(object):
|  26|    |-  """Manages the user's preferred text editor."""
|    |  27|+    """Manages the user's preferred text editor."""
|  27|  28| 
|  28|    |-  _editor = None
|  29|    |-  globalConfig = None
|    |  29|+    _editor = None
|    |  30|+    globalConfig = None
|  30|  31| 
|  31|    |-  @classmethod
|  32|    |-  def _GetEditor(cls):
|  33|    |-    if cls._editor is None:
|  34|    |-      cls._editor = cls._SelectEditor()
|  35|    |-    return cls._editor
|    |  32|+    @classmethod
|    |  33|+    def _GetEditor(cls):
|    |  34|+        if cls._editor is None:
|    |  35|+            cls._editor = cls._SelectEditor()
|    |  36|+        return cls._editor
|  36|  37| 
|  37|    |-  @classmethod
|  38|    |-  def _SelectEditor(cls):
|  39|    |-    e = os.getenv('GIT_EDITOR')
|  40|    |-    if e:
|  41|    |-      return e
|    |  38|+    @classmethod
|    |  39|+    def _SelectEditor(cls):
|    |  40|+        e = os.getenv('GIT_EDITOR')
|    |  41|+        if e:
|    |  42|+            return e
|  42|  43| 
|  43|    |-    if cls.globalConfig:
|  44|    |-      e = cls.globalConfig.GetString('core.editor')
|  45|    |-      if e:
|  46|    |-        return e
|    |  44|+        if cls.globalConfig:
|    |  45|+            e = cls.globalConfig.GetString('core.editor')
|    |  46|+            if e:
|    |  47|+                return e
|  47|  48| 
|  48|    |-    e = os.getenv('VISUAL')
|  49|    |-    if e:
|  50|    |-      return e
|    |  49|+        e = os.getenv('VISUAL')
|    |  50|+        if e:
|    |  51|+            return e
|  51|  52| 
|  52|    |-    e = os.getenv('EDITOR')
|  53|    |-    if e:
|  54|    |-      return e
|    |  53|+        e = os.getenv('EDITOR')
|    |  54|+        if e:
|    |  55|+            return e
|  55|  56| 
|  56|    |-    if os.getenv('TERM') == 'dumb':
|  57|    |-      print(
|  58|    |-"""No editor specified in GIT_EDITOR, core.editor, VISUAL or EDITOR.
|    |  57|+        if os.getenv('TERM') == 'dumb':
|    |  58|+            print(
|    |  59|+                """No editor specified in GIT_EDITOR, core.editor, VISUAL or EDITOR.
|  59|  60| Tried to fall back to vi but terminal is dumb.  Please configure at
|  60|  61| least one of these before using this command.""", file=sys.stderr)
|  61|  62|       sys.exit(1)
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/editor.py
|    |++++| /app/editor.py
[INFO][02:00:45] Applied 'ShowPatchAction' on 'editor.py' from 'PEP8Bear'.
|  58|  58| """No editor specified in GIT_EDITOR, core.editor, VISUAL or EDITOR.
|  59|  59| Tried to fall back to vi but terminal is dumb.  Please configure at
|  60|  60| least one of these before using this command.""", file=sys.stderr)
|  61|    |-      sys.exit(1)
|    |  61|+            sys.exit(1)
|  62|  62| 
|  63|    |-    return 'vi'
|    |  63|+        return 'vi'
|  64|  64| 
|  65|    |-  @classmethod
|  66|    |-  def EditString(cls, data):
|  67|    |-    """Opens an editor to edit the given content.
|    |  65|+    @classmethod
|    |  66|+    def EditString(cls, data):
|    |  67|+        """Opens an editor to edit the given content.
|  68|  68| 
|  69|    |-       Args:
|  70|    |-         data        : the text to edit
|    |  69|+           Args:
|    |  70|+             data        : the text to edit
|  71|  71| 
|  72|    |-      Returns:
|  73|    |-        new value of edited text; None if editing did not succeed
|  74|    |-    """
|  75|    |-    editor = cls._GetEditor()
|  76|    |-    if editor == ':':
|  77|    |-      return data
|    |  72|+          Returns:
|    |  73|+            new value of edited text; None if editing did not succeed
|    |  74|+        """
|    |  75|+        editor = cls._GetEditor()
|    |  76|+        if editor == ':':
|    |  77|+            return data
|  78|  78| 
|  79|    |-    fd, path = tempfile.mkstemp()
|  80|    |-    try:
|  81|    |-      os.write(fd, data)
|  82|    |-      os.close(fd)
|  83|    |-      fd = None
|    |  79|+        fd, path = tempfile.mkstemp()
|    |  80|+        try:
|    |  81|+            os.write(fd, data)
|    |  82|+            os.close(fd)
|    |  83|+            fd = None
|  84|  84| 
|  85|    |-      if re.compile("^.*[$ \t'].*$").match(editor):
|  86|    |-        args = [editor + ' "$@"', 'sh']
|  87|    |-        shell = True
|  88|    |-      else:
|  89|    |-        args = [editor]
|  90|    |-        shell = False
|  91|    |-      args.append(path)
|    |  85|+            if re.compile("^.*[$ \t'].*$").match(editor):
|    |  86|+                args = [editor + ' "$@"', 'sh']
|    |  87|+                shell = True
|    |  88|+            else:
|    |  89|+                args = [editor]
|    |  90|+                shell = False
|    |  91|+            args.append(path)
|  92|  92| 
|  93|    |-      try:
|  94|    |-        rc = subprocess.Popen(args, shell=shell).wait()
|  95|    |-      except OSError as e:
|  96|    |-        raise EditorError('editor failed, %s: %s %s'
|  97|    |-          % (str(e), editor, path))
|  98|    |-      if rc != 0:
|  99|    |-        raise EditorError('editor failed with exit status %d: %s %s'
| 100|    |-          % (rc, editor, path))
|    |  93|+            try:
|    |  94|+                rc = subprocess.Popen(args, shell=shell).wait()
|    |  95|+            except OSError as e:
|    |  96|+                raise EditorError('editor failed, %s: %s %s'
|    |  97|+                                  % (str(e), editor, path))
|    |  98|+            if rc != 0:
|    |  99|+                raise EditorError('editor failed with exit status %d: %s %s'
|    | 100|+                                  % (rc, editor, path))
| 101| 101| 
| 102|    |-      fd2 = open(path)
| 103|    |-      try:
| 104|    |-        return fd2.read()
| 105|    |-      finally:
| 106|    |-        fd2.close()
| 107|    |-    finally:
| 108|    |-      if fd:
| 109|    |-        os.close(fd)
| 110|    |-      os.remove(path)
|    | 102|+            fd2 = open(path)
|    | 103|+            try:
|    | 104|+                return fd2.read()
|    | 105|+            finally:
|    | 106|+                fd2.close()
|    | 107|+        finally:
|    | 108|+            if fd:
|    | 109|+                os.close(fd)
|    | 110|+            os.remove(path)
[INFO][02:00:45] Applied 'ShowPatchAction' on 'editor.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | 
The code does not comply to PEP8.
|----|    | /app/wrapper.py
|    |++++| /app/wrapper.py
|  20|  20| 
|  21|  21| 
|  22|  22| def WrapperPath():
|  23|    |-  return os.path.join(os.path.dirname(__file__), 'repo')
|    |  23|+    return os.path.join(os.path.dirname(__file__), 'repo')
|  24|  24| 
|  25|  25| _wrapper_module = None
|    |  26|+
|    |  27|+
|  26|  28| def Wrapper():
|  27|    |-  global _wrapper_module
|  28|    |-  if not _wrapper_module:
|  29|    |-    _wrapper_module = imp.load_source('wrapper', WrapperPath())
|  30|    |-  return _wrapper_module
|    |  29|+    global _wrapper_module
|    |  30|+    if not _wrapper_module:
|    |  31|+        _wrapper_module = imp.load_source('wrapper', WrapperPath())
|    |  32|+    return _wrapper_module
[INFO][02:00:45] Applied 'ShowPatchAction' on 'wrapper.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/error.py
|    |++++| /app/error.py
|  13|  13| # See the License for the specific language governing permissions and
|  14|  14| # limitations under the License.
|  15|  15| 
|    |  16|+
|  16|  17| class ManifestParseError(Exception):
|  17|    |-  """Failed to parse the manifest file.
|  18|    |-  """
|    |  18|+    """Failed to parse the manifest file.
|    |  19|+    """
|    |  20|+
|  19|  21| 
|  20|  22| class ManifestInvalidRevisionError(Exception):
|  21|  23|   """The revision value in a project is incorrect.
[INFO][02:00:46] Applied 'ShowPatchAction' on 'error.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/error.py
|    |++++| /app/error.py
|  18|  18|   """
|  19|  19| 
|  20|  20| class ManifestInvalidRevisionError(Exception):
|  21|    |-  """The revision value in a project is incorrect.
|  22|    |-  """
|    |  21|+    """The revision value in a project is incorrect.
|    |  22|+    """
|    |  23|+
|  23|  24| 
|  24|  25| class NoManifestException(Exception):

[INFO][02:00:46] Applied 'ShowPatchAction' on 'error.py' from 'PEP8Bear'.
|  25|  26|   """The required manifest does not exist.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/error.py
|    |++++| /app/error.py
|  22|  22|   """
|  23|  23| 
|  24|  24| class NoManifestException(Exception):
|  25|    |-  """The required manifest does not exist.
|  26|    |-  """
|  27|    |-  def __init__(self, path, reason):
|  28|    |-    super(NoManifestException, self).__init__()
|  29|    |-    self.path = path
|  30|    |-    self.reason = reason
|    |  25|+    """The required manifest does not exist.
|    |  26|+    """
|  31|  27| 
|  32|    |-  def __str__(self):
|  33|    |-    return self.reason
|    |  28|+    def __init__(self, path, reason):
|    |  29|+        super(NoManifestException, self).__init__()
|    |  30|+        self.path = path
|    |  31|+        self.reason = reason
|    |  32|+
|    |  33|+    def __str__(self):
|    |  34|+        return self.reason
|    |  35|+
|  34|  36| 
|  35|  37| class EditorError(Exception):
|  36|  38|   """Unspecified error from the user's text editor.
[INFO][02:00:46] Applied 'ShowPatchAction' on 'error.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/error.py
|    |++++| /app/error.py
|  33|  33|     return self.reason
|  34|  34| 
|  35|  35| class EditorError(Exception):
|  36|    |-  """Unspecified error from the user's text editor.
|  37|    |-  """
|  38|    |-  def __init__(self, reason):
|  39|    |-    super(EditorError, self).__init__()
|  40|    |-    self.reason = reason
|    |  36|+    """Unspecified error from the user's text editor.
|    |  37|+    """
|  41|  38| 
|  42|    |-  def __str__(self):
|  43|    |-    return self.reason
|    |  39|+    def __init__(self, reason):
|    |  40|+        super(EditorError, self).__init__()
|    |  41|+        self.reason = reason
|    |  42|+
|    |  43|+    def __str__(self):
|    |  44|+        return self.reason
|    |  45|+
|  44|  46| 
|  45|  47| class GitError(Exception):
|  46|  48|   """Unspecified internal error from git.
[INFO][02:00:46] Applied 'ShowPatchAction' on 'error.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/error.py
|    |++++| /app/error.py
|  43|  43|     return self.reason
|  44|  44| 
|  45|  45| class GitError(Exception):
|  46|    |-  """Unspecified internal error from git.
|  47|    |-  """
|  48|    |-  def __init__(self, command):
|  49|    |-    super(GitError, self).__init__()
|  50|    |-    self.command = command
|    |  46|+    """Unspecified internal error from git.
|    |  47|+    """
|  51|  48| 
|  52|    |-  def __str__(self):
|  53|    |-    return self.command
|    |  49|+    def __init__(self, command):
|    |  50|+        super(GitError, self).__init__()
|    |  51|+        self.command = command
|    |  52|+
|    |  53|+    def __str__(self):
|    |  54|+        return self.command
|    |  55|+
|  54|  56| 
|  55|  57| class UploadError(Exception):

|  56|  58|   """A bundle upload to Gerrit did not succeed.
[INFO][02:00:46] Applied 'ShowPatchAction' on 'error.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/error.py
|    |++++| /app/error.py
|  53|  53|     return self.command
|  54|  54| 
|  55|  55| class UploadError(Exception):
|  56|    |-  """A bundle upload to Gerrit did not succeed.
|  57|    |-  """
|  58|    |-  def __init__(self, reason):
|  59|    |-    super(UploadError, self).__init__()
|  60|    |-    self.reason = reason
|    |  56|+    """A bundle upload to Gerrit did not succeed.
|    |  57|+    """
|  61|  58| 
|  62|    |-  def __str__(self):
|  63|    |-    return self.reason
|    |  59|+    def __init__(self, reason):
|    |  60|+        super(UploadError, self).__init__()
|    |  61|+        self.reason = reason
|    |  62|+
|    |  63|+    def __str__(self):
|    |  64|+        return self.reason
|    |  65|+
|  64|  66| 
|  65|  67| class DownloadError(Exception):
|  66|  68|   """Cannot download a repository.
[INFO][02:00:46] Applied 'ShowPatchAction' on 'error.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/error.py
|    |++++| /app/error.py
|  63|  63|     return self.reason
|  64|  64| 
|  65|  65| class DownloadError(Exception):
|  66|    |-  """Cannot download a repository.
|  67|    |-  """
|  68|    |-  def __init__(self, reason):
|  69|    |-    super(DownloadError, self).__init__()
|  70|    |-    self.reason = reason
|    |  66|+    """Cannot download a repository.
|    |  67|+    """
|  71|  68| 
|  72|    |-  def __str__(self):
|  73|    |-    return self.reason
|    |  69|+    def __init__(self, reason):
|    |  70|+        super(DownloadError, self).__init__()
|    |  71|+        self.reason = reason
|    |  72|+
|    |  73|+    def __str__(self):
|    |  74|+        return self.reason
|    |  75|+
|  74|  76| 
|  75|  77| class NoSuchProjectError(Exception):
|  76|  78|   """A specified project does not exist in the work tree.
[INFO][02:00:46] Applied 'ShowPatchAction' on 'error.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/error.py
|    |++++| /app/error.py
|  73|  73|     return self.reason
|  74|  74| 
|  75|  75| class NoSuchProjectError(Exception):
|  76|    |-  """A specified project does not exist in the work tree.

|  77|    |-  """
|  78|    |-  def __init__(self, name=None):
|  79|    |-    super(NoSuchProjectError, self).__init__()
|  80|    |-    self.name = name
|    |  76|+    """A specified project does not exist in the work tree.
|    |  77|+    """
|  81|  78| 
|  82|    |-  def __str__(self):
|  83|    |-    if self.name is None:
|  84|    |-      return 'in current directory'
|  85|    |-    return self.name
|    |  79|+    def __init__(self, name=None):
|    |  80|+        super(NoSuchProjectError, self).__init__()
|    |  81|+        self.name = name
|    |  82|+
|    |  83|+    def __str__(self):
|    |  84|+        if self.name is None:
|    |  85|+            return 'in current directory'
|    |  86|+        return self.name
|  86|  87| 
|  87|  88| 
|  88|  89| class InvalidProjectGroupsError(Exception):
[INFO][02:00:46] Applied 'ShowPatchAction' on 'error.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/error.py
|    |++++| /app/error.py
|  86|  86| 
|  87|  87| 
|  88|  88| class InvalidProjectGroupsError(Exception):
|  89|    |-  """A specified project is not suitable for the specified groups
|  90|    |-  """
|  91|    |-  def __init__(self, name=None):
|  92|    |-    super(InvalidProjectGroupsError, self).__init__()
|  93|    |-    self.name = name
|    |  89|+    """A specified project is not suitable for the specified groups
|    |  90|+    """
|  94|  91| 
|  95|    |-  def __str__(self):
|  96|    |-    if self.name is None:
|  97|    |-      return 'in current directory'
|  98|    |-    return self.name
|    |  92|+    def __init__(self, name=None):
|    |  93|+        super(InvalidProjectGroupsError, self).__init__()
|    |  94|+        self.name = name
|    |  95|+
|    |  96|+    def __str__(self):
|    |  97|+        if self.name is None:
|    |  98|+            return 'in current directory'
|    |  99|+        return self.name
|    | 100|+
|  99| 101| 
| 100| 102| class RepoChangedException(Exception):
| 101| 103|   """Thrown if 'repo sync' results in repo updating its internal
[INFO][02:00:46] Applied 'ShowPatchAction' on 'error.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/error.py
|    |++++| /app/error.py
|  98|  98|     return self.name
|  99|  99| 
| 100| 100| class RepoChangedException(Exception):
| 101|    |-  """Thrown if 'repo sync' results in repo updating its internal
| 102|    |-     repo or manifest repositories.  In this special case we must
| 103|    |-     use exec to re-execute repo with the new code and manifest.
| 104|    |-  """
| 105|    |-  def __init__(self, extra_args=None):
| 106|    |-    super(RepoChangedException, self).__init__()
| 107|    |-    self.extra_args = extra_args or []
|    | 101|+    """Thrown if 'repo sync' results in repo updating its internal
|    | 102|+       repo or manifest repositories.  In this special case we must
|    | 103|+       use exec to re-execute repo with the new code and manifest.
|    | 104|+    """
|    | 105|+
|    | 106|+    def __init__(self, extra_args=None):
|    | 107|+        super(RepoChangedException, self).__init__()
|    | 108|+        self.extra_args = extra_args or []
|    | 109|+
| 108| 110| 
| 109| 111| class HookError(Exception):
| 110| 112|   """Thrown if a 'repo-hook' could not be run.
[INFO][02:00:46] Applied 'ShowPatchAction' on 'error.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/error.py
|    |++++| /app/error.py
| 107| 107|     self.extra_args = extra_args or []
| 108| 108| 
| 109| 109| class HookError(Exception):
| 110|    |-  """Thrown if a 'repo-hook' could not be run.
|    | 110|+    """Thrown if a 'repo-hook' could not be run.
| 111| 111| 
| 112|    |-  The common case is that the file wasn't present when we tried to run it.
| 113|    |-  """
|    | 112|+    The common case is that the file wasn't present when we tried to run it.
|    | 113|+    """
[INFO][02:00:46] Applied 'ShowPatchAction' on 'error.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/smartsync.py
|    |++++| /app/subcmds/smartsync.py
|  15|  15| 
|  16|  16| from subcmds.sync import Sync
|  17|  17| 
|    |  18|+
|  18|  19| class Smartsync(Sync):
|  19|    |-  common = True
|  20|    |-  helpSummary = "Update working tree to the latest known good revision"
|  21|    |-  helpUsage = """
|    |  20|+    common = True
|    |  21|+    helpSummary = "Update working tree to the latest known good revision"
|    |  22|+    helpUsage = """
|  22|  23| %prog [<project>...]
|  23|  24| """
|  24|  25|   helpDescription = """
[INFO][02:00:46] Applied 'ShowPatchAction' on 'subcmds/smartsync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/smartsync.py
|    |++++| /app/subcmds/smartsync.py
|  21|  21|   helpUsage = """
|  22|  22| %prog [<project>...]
|  23|  23| """
|  24|    |-  helpDescription = """
|    |  24|+    helpDescription = """
|  25|  25| The '%prog' command is a shortcut for sync -s.
|  26|  26| """
|  27|  27| 
[INFO][02:00:46] Applied 'ShowPatchAction' on 'subcmds/smartsync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/smartsync.py
|    |++++| /app/subcmds/smartsync.py
|  25|  25| The '%prog' command is a shortcut for sync -s.
|  26|  26| """
|  27|  27| 
|  28|    |-  def _Options(self, p):
|  29|    |-    Sync._Options(self, p, show_smart=False)
|    |  28|+    def _Options(self, p):
|    |  29|+        Sync._Options(self, p, show_smart=False)
|  30|  30| 
|  31|    |-  def Execute(self, opt, args):
|  32|    |-    opt.smart_sync = True
|  33|    |-    Sync.Execute(self, opt, args)
|    |  31|+    def Execute(self, opt, args):
|    |  32|+        opt.smart_sync = True
|    |  33|+        Sync.Execute(self, opt, args)
[INFO][02:00:46] Applied 'ShowPatchAction' on 'subcmds/smartsync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/rebase.py
|    |++++| /app/subcmds/rebase.py
|  19|  19| from command import Command
|  20|  20| from git_command import GitCommand
|  21|  21| 
|    |  22|+
|  22|  23| class Rebase(Command):
|  23|    |-  common = True
|  24|    |-  helpSummary = "Rebase local branches on upstream branch"
|  25|    |-  helpUsage = """
|    |  24|+    common = True
|    |  25|+    helpSummary = "Rebase local branches on upstream branch"
|    |  26|+    helpUsage = """
|  26|  27| %prog {[<project>...] | -i <project>...}
|  27|  28| """
|  28|  29|   helpDescription = """
[INFO][02:00:46] Applied 'ShowPatchAction' on 'subcmds/rebase.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/rebase.py
|    |++++| /app/subcmds/rebase.py
|  25|  25|   helpUsage = """
|  26|  26| %prog {[<project>...] | -i <project>...}
|  27|  27| """
|  28|    |-  helpDescription = """
|    |  28|+    helpDescription = """
|  29|  29| '%prog' uses git rebase to move local changes in the current topic branch to
|  30|  30| the HEAD of the upstream history, useful when you have made commits in a topic
|  31|  31| branch but need to incorporate new upstream changes "underneath" them.
[INFO][02:00:46] Applied 'ShowPatchAction' on 'subcmds/rebase.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/rebase.py
|    |++++| /app/subcmds/rebase.py
|  31|  31| branch but need to incorporate new upstream changes "underneath" them.
|  32|  32| """
|  33|  33| 
|  34|    |-  def _Options(self, p):
|  35|    |-    p.add_option('-i', '--interactive',
|  36|    |-                dest="interactive", action="store_true",
|  37|    |-                help="interactive rebase (single project only)")
|    |  34|+    def _Options(self, p):
|    |  35|+        p.add_option('-i', '--interactive',
|    |  36|+                     dest="interactive", action="store_true",
|    |  37|+                     help="interactive rebase (single project only)")
|  38|  38| 
|  39|    |-    p.add_option('-f', '--force-rebase',
|  40|    |-                 dest='force_rebase', action='store_true',
|  41|    |-                 help='Pass --force-rebase to git rebase')
|  42|    |-    p.add_option('--no-ff',
|  43|    |-                 dest='no_ff', action='store_true',
|  44|    |-                 help='Pass --no-ff to git rebase')
|  45|    |-    p.add_option('-q', '--quiet',
|  46|    |-                 dest='quiet', action='store_true',
|  47|    |-                 help='Pass --quiet to git rebase')
|  48|    |-    p.add_option('--autosquash',
|  49|    |-                 dest='autosquash', action='store_true',
|  50|    |-                 help='Pass --autosquash to git rebase')
|  51|    |-    p.add_option('--whitespace',
|  52|    |-                 dest='whitespace', action='store', metavar='WS',
|  53|    |-                 help='Pass --whitespace to git rebase')
|  54|    |-    p.add_option('--auto-stash',
|  55|    |-                 dest='auto_stash', action='store_true',
|  56|    |-                 help='Stash local modifications before starting')
|  57|    |-    p.add_option('-m', '--onto-manifest',
|  58|    |-                 dest='onto_manifest', action='store_true',
|  59|    |-                 help='Rebase onto the manifest version instead of upstream '
|  60|    |-                      'HEAD.  This helps to make sure the local tree stays '
|  61|    |-                      'consistent if you previously synced to a manifest.')
|    |  39|+        p.add_option('-f', '--force-rebase',
|    |  40|+                     dest='force_rebase', action='store_true',
|    |  41|+                     help='Pass --force-rebase to git rebase')
|    |  42|+        p.add_option('--no-ff',
|    |  43|+                     dest='no_ff', action='store_true',
|    |  44|+                     help='Pass --no-ff to git rebase')
|    |  45|+        p.add_option('-q', '--quiet',
|    |  46|+                     dest='quiet', action='store_true',
|    |  47|+                     help='Pass --quiet to git rebase')
|    |  48|+        p.add_option('--autosquash',
|    |  49|+                     dest='autosquash', action='store_true',
|    |  50|+                     help='Pass --autosquash to git rebase')
|    |  51|+        p.add_option('--whitespace',
|    |  52|+                     dest='whitespace', action='store', metavar='WS',
|    |  53|+                     help='Pass --whitespace to git rebase')
|    |  54|+        p.add_option('--auto-stash',
|    |  55|+                     dest='auto_stash', action='store_true',
|    |  56|+                     help='Stash local modifications before starting')
|    |  57|+        p.add_option('-m', '--onto-manifest',
|    |  58|+                     dest='onto_manifest', action='store_true',
|    |  59|+                     help='Rebase onto the manifest version instead of upstream '
|    |  60|+                          'HEAD.  This helps to make sure the local tree stays '
|    |  61|+                          'consistent if you previously synced to a manifest.')
|  62|  62| 
|  63|    |-  def Execute(self, opt, args):
|  64|    |-    all_projects = self.GetProjects(args)
|  65|    |-    one_project = len(all_projects) == 1
|    |  63|+    def Execute(self, opt, args):
|    |  64|+        all_projects = self.GetProjects(args)
|    |  65|+        one_project = len(all_projects) == 1
|  66|  66| 
|  67|    |-    if opt.interactive and not one_project:
|  68|    |-      print('error: interactive rebase not supported with multiple projects',
|  69|    |-            file=sys.stderr)
|  70|    |-      if len(args) == 1:
|  71|    |-        print('note: project %s is mapped to more than one path' % (args[0],),
|  72|    |-            file=sys.stderr)
|  73|    |-      return -1
|  74|    |-
|  75|    |-    for project in all_projects:
|  76|    |-      cb = project.CurrentBranch
|  77|    |-      if not cb:
|  78|    |-        if one_project:
|  79|    |-          print("error: project %s has a detached HEAD" % project.relpath,
|  80|    |-                file=sys.stderr)
|  81|    |-          return -1
|  82|    |-        # ignore branches with detatched HEADs
|  83|    |-        continue
|  84|    |-
|  85|    |-      upbranch = project.GetBranch(cb)
|  86|    |-      if not upbranch.LocalMerge:
|  87|    |-        if one_project:
|  88|    |-          print("error: project %s does not track any remote branches"
|  89|    |-                % project.relpath, file=sys.stderr)
|  90|    |-          return -1
|  91|    |-        # ignore branches without remotes
|  92|    |-        continue
|  93|    |-
|  94|    |-      args = ["rebase"]
|  95|    |-
|  96|    |-      if opt.whitespace:
|  97|    |-        args.append('--whitespace=%s' % opt.whitespace)
|  98|    |-
|  99|    |-      if opt.quiet:
| 100|    |-        args.append('--quiet')
| 101|    |-
| 102|    |-      if opt.force_rebase:
| 103|    |-        args.append('--force-rebase')
| 104|    |-
| 105|    |-      if opt.no_ff:
| 106|    |-        args.append('--no-ff')
| 107|    |-
| 108|    |-      if opt.autosquash:
| 109|    |-        args.append('--autosquash')
| 110|    |-
| 111|    |-      if opt.interactive:
| 112|    |-        args.append("-i")
| 113|    |-
| 114|    |-      if opt.onto_manifest:
| 115|    |-        args.append('--onto')
| 116|    |-        args.append(project.revisionExpr)
| 117|    |-
| 118|    |-      args.append(upbranch.LocalMerge)
| 119|    |-
| 120|    |-      print('# %s: rebasing %s -> %s'
| 121|    |-            % (project.relpath, cb, upbranch.LocalMerge), file=sys.stderr)
| 122|    |-
| 123|    |-      needs_stash = False
| 124|    |-      if opt.auto_stash:
| 125|    |-        stash_args = ["update-index", "--refresh", "-q"]
| 126|    |-
| 127|    |-        if GitCommand(project, stash_args).Wait() != 0:
| 128|    |-          needs_stash = True
| 129|    |-          # Dirty index, requires stash...
| 130|    |-          stash_args = ["stash"]
| 131|    |-
| 132|    |-          if GitCommand(project, stash_args).Wait() != 0:
|    |  67|+        if opt.interactive and not one_project:
|    |  68|+            print('error: interactive rebase not supported with multiple projects',
|    |  69|+                  file=sys.stderr)
|    |  70|+            if len(args) == 1:
|    |  71|+                print('note: project %s is mapped to more than one path' % (args[0],),
|    |  72|+                      file=sys.stderr)
| 133|  73|             return -1
| 134|  74| 
| 135|  75|       if GitCommand(project, args).Wait() != 0:
[INFO][02:00:46] Applied 'ShowPatchAction' on 'subcmds/rebase.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.

|----|    | /app/subcmds/rebase.py
|    |++++| /app/subcmds/rebase.py
| 132| 132|           if GitCommand(project, stash_args).Wait() != 0:
| 133| 133|             return -1
| 134| 134| 
| 135|    |-      if GitCommand(project, args).Wait() != 0:
| 136|    |-        return -1
| 137|    |-
| 138|    |-      if needs_stash:
| 139|    |-        stash_args.append('pop')
| 140|    |-        stash_args.append('--quiet')
| 141|    |-        if GitCommand(project, stash_args).Wait() != 0:
| 142|    |-          return -1
|    | 135|+        for project in all_projects:
|    | 136|+            cb = project.CurrentBranch
|    | 137|+            if not cb:
|    | 138|+                if one_project:
|    | 139|+                    print("error: project %s has a detached HEAD" % project.relpath,
|    | 140|+                          file=sys.stderr)
|    | 141|+                    return -1
|    | 142|+                # ignore branches with detatched HEADs
|    | 143|+                continue
|    | 144|+
|    | 145|+            upbranch = project.GetBranch(cb)
|    | 146|+            if not upbranch.LocalMerge:
|    | 147|+                if one_project:
|    | 148|+                    print("error: project %s does not track any remote branches"
|    | 149|+                          % project.relpath, file=sys.stderr)
|    | 150|+                    return -1
|    | 151|+                # ignore branches without remotes
|    | 152|+                continue
|    | 153|+
|    | 154|+            args = ["rebase"]
|    | 155|+
|    | 156|+            if opt.whitespace:
|    | 157|+                args.append('--whitespace=%s' % opt.whitespace)
|    | 158|+
|    | 159|+            if opt.quiet:
|    | 160|+                args.append('--quiet')
|    | 161|+
|    | 162|+            if opt.force_rebase:
|    | 163|+                args.append('--force-rebase')
|    | 164|+
|    | 165|+            if opt.no_ff:
|    | 166|+                args.append('--no-ff')
|    | 167|+
|    | 168|+            if opt.autosquash:
|    | 169|+                args.append('--autosquash')
|    | 170|+
|    | 171|+            if opt.interactive:
|    | 172|+                args.append("-i")
|    | 173|+
|    | 174|+            if opt.onto_manifest:
|    | 175|+                args.append('--onto')
|    | 176|+                args.append(project.revisionExpr)
|    | 177|+
|    | 178|+            args.append(upbranch.LocalMerge)
|    | 179|+
|    | 180|+            print('# %s: rebasing %s -> %s'
|    | 181|+                  % (project.relpath, cb, upbranch.LocalMerge), file=sys.stderr)
|    | 182|+
|    | 183|+            needs_stash = False
|    | 184|+            if opt.auto_stash:
|    | 185|+                stash_args = ["update-index", "--refresh", "-q"]
|    | 186|+
|    | 187|+                if GitCommand(project, stash_args).Wait() != 0:
|    | 188|+                    needs_stash = True
|    | 189|+                    # Dirty index, requires stash...
|    | 190|+                    stash_args = ["stash"]
|    | 191|+
|    | 192|+                    if GitCommand(project, stash_args).Wait() != 0:
|    | 193|+                        return -1
|    | 194|+
|    | 195|+            if GitCommand(project, args).Wait() != 0:
|    | 196|+                return -1
|    | 197|+
|    | 198|+            if needs_stash:
|    | 199|+                stash_args.append('pop')
|    | 200|+                stash_args.append('--quiet')
|    | 201|+                if GitCommand(project, stash_args).Wait() != 0:
|    | 202|+                    return -1
[INFO][02:00:46] Applied 'ShowPatchAction' on 'subcmds/rebase.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/download.py
|    |++++| /app/subcmds/download.py
|  22|  22| 
|  23|  23| CHANGE_RE = re.compile(r'^([1-9][0-9]*)(?:[/\.-]([1-9][0-9]*))?$')
|  24|  24| 
|    |  25|+
|  25|  26| class Download(Command):
|  26|    |-  common = True
|  27|    |-  helpSummary = "Download and checkout a change"
|  28|    |-  helpUsage = """
|    |  27|+    common = True
|    |  28|+    helpSummary = "Download and checkout a change"
|    |  29|+    helpUsage = """
|  29|  30| %prog {project change[/patchset]}...
|  30|  31| """
|  31|  32|   helpDescription = """
[INFO][02:00:46] Applied 'ShowPatchAction' on 'subcmds/download.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/download.py
|    |++++| /app/subcmds/download.py
|  28|  28|   helpUsage = """
|  29|  29| %prog {project change[/patchset]}...
|  30|  30| """
|  31|    |-  helpDescription = """
|    |  31|+    helpDescription = """
|  32|  32| The '%prog' command downloads a change from the review system and
|  33|  33| makes it available in your project's local working directory.
|  34|  34| """
[INFO][02:00:46] Applied 'ShowPatchAction' on 'subcmds/download.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/download.py
|    |++++| /app/subcmds/download.py
|  33|  33| makes it available in your project's local working directory.
|  34|  34| """
|  35|  35| 
|  36|    |-  def _Options(self, p):
|  37|    |-    p.add_option('-c', '--cherry-pick',
|  38|    |-                 dest='cherrypick', action='store_true',
|  39|    |-                 help="cherry-pick instead of checkout")
|  40|    |-    p.add_option('-r', '--revert',
|  41|    |-                 dest='revert', action='store_true',
|  42|    |-                 help="revert instead of checkout")
|  43|    |-    p.add_option('-f', '--ff-only',
|  44|    |-                 dest='ffonly', action='store_true',
|  45|    |-                 help="force fast-forward merge")
|    |  36|+    def _Options(self, p):
|    |  37|+        p.add_option('-c', '--cherry-pick',
|    |  38|+                     dest='cherrypick', action='store_true',
|    |  39|+                     help="cherry-pick instead of checkout")
|    |  40|+        p.add_option('-r', '--revert',
|    |  41|+                     dest='revert', action='store_true',
|    |  42|+                     help="revert instead of checkout")
|    |  43|+        p.add_option('-f', '--ff-only',
|    |  44|+                     dest='ffonly', action='store_true',
|    |  45|+                     help="force fast-forward merge")
|  46|  46| 
|  47|    |-  def _ParseChangeIds(self, args):
|  48|    |-    if not args:
|  49|    |-      self.Usage()
|    |  47|+    def _ParseChangeIds(self, args):
|    |  48|+        if not args:
|    |  49|+            self.Usage()
|  50|  50| 
|  51|    |-    to_get = []
|  52|    |-    project = None
|    |  51|+        to_get = []
|    |  52|+        project = None
|  53|  53| 
|  54|    |-    for a in args:
|  55|    |-      m = CHANGE_RE.match(a)
|  56|    |-      if m:
|  57|    |-        if not project:
|  58|    |-          self.Usage()
|  59|    |-        chg_id = int(m.group(1))
|  60|    |-        if m.group(2):
|  61|    |-          ps_id = int(m.group(2))
|  62|    |-        else:
|  63|    |-          ps_id = 1
|  64|    |-        to_get.append((project, chg_id, ps_id))
|  65|    |-      else:
|  66|    |-        project = self.GetProjects([a])[0]
|  67|    |-    return to_get
|    |  54|+        for a in args:
|    |  55|+            m = CHANGE_RE.match(a)
|    |  56|+            if m:
|    |  57|+                if not project:
|    |  58|+                    self.Usage()
|    |  59|+                chg_id = int(m.group(1))
|    |  60|+                if m.group(2):
|    |  61|+                    ps_id = int(m.group(2))
|    |  62|+                else:
|    |  63|+                    ps_id = 1
|    |  64|+                to_get.append((project, chg_id, ps_id))
|    |  65|+            else:
|    |  66|+                project = self.GetProjects([a])[0]
|    |  67|+        return to_get
|  68|  68| 
|  69|    |-  def Execute(self, opt, args):
|  70|    |-    for project, change_id, ps_id in self._ParseChangeIds(args):
|  71|    |-      dl = project.DownloadPatchSet(change_id, ps_id)
|  72|    |-      if not dl:
|  73|    |-        print('[%s] change %d/%d not found'
|  74|    |-              % (project.name, change_id, ps_id),
|  75|    |-              file=sys.stderr)
|  76|    |-        sys.exit(1)
|    |  69|+    def Execute(self, opt, args):
|    |  70|+        for project, change_id, ps_id in self._ParseChangeIds(args):
|    |  71|+            dl = project.DownloadPatchSet(change_id, ps_id)
|    |  72|+            if not dl:
|    |  73|+                print('[%s] change %d/%d not found'
|    |  74|+                      % (project.name, change_id, ps_id),
|    |  75|+                      file=sys.stderr)
|    |  76|+                sys.exit(1)
|  77|  77| 
|  78|    |-      if not opt.revert and not dl.commits:
|  79|    |-        print('[%s] change %d/%d has already been merged'
|  80|    |-              % (project.name, change_id, ps_id),
|  81|    |-              file=sys.stderr)
|  82|    |-        continue
|    |  78|+            if not opt.revert and not dl.commits:
|    |  79|+                print('[%s] change %d/%d has already been merged'
|    |  80|+                      % (project.name, change_id, ps_id),
|    |  81|+                      file=sys.stderr)
|    |  82|+                continue
|  83|  83| 
|  84|    |-      if len(dl.commits) > 1:
|  85|    |-        print('[%s] %d/%d depends on %d unmerged changes:' \
|  86|    |-              % (project.name, change_id, ps_id, len(dl.commits)),
|  87|    |-              file=sys.stderr)
|  88|    |-        for c in dl.commits:
|  89|    |-          print('  %s' % (c), file=sys.stderr)
|  90|    |-      if opt.cherrypick:
|  91|    |-        try:
|  92|    |-          project._CherryPick(dl.commit)
|  93|    |-        except GitError:
|  94|    |-          print('[%s] Could not complete the cherry-pick of %s' \
|  95|    |-                % (project.name, dl.commit), file=sys.stderr)
|  96|    |-          sys.exit(1)
|    |  84|+            if len(dl.commits) > 1:
|    |  85|+                print('[%s] %d/%d depends on %d unmerged changes:'
|    |  86|+                      % (project.name, change_id, ps_id, len(dl.commits)),
|    |  87|+                      file=sys.stderr)
|    |  88|+                for c in dl.commits:
|    |  89|+                    print('  %s' % (c), file=sys.stderr)
|    |  90|+            if opt.cherrypick:
|    |  91|+                try:
|    |  92|+                    project._CherryPick(dl.commit)
|    |  93|+                except GitError:
|    |  94|+                    print('[%s] Could not complete the cherry-pick of %s'
|    |  95|+                          % (project.name, dl.commit), file=sys.stderr)
|    |  96|+                    sys.exit(1)
|  97|  97| 
|  98|    |-      elif opt.revert:
|  99|    |-        project._Revert(dl.commit)
| 100|    |-      elif opt.ffonly:
| 101|    |-        project._FastForward(dl.commit, ffonly=True)
| 102|    |-      else:
| 103|    |-        project._Checkout(dl.commit)
|    |  98|+            elif opt.revert:
|    |  99|+                project._Revert(dl.commit)
|    | 100|+            elif opt.ffonly:
|    | 101|+                project._FastForward(dl.commit, ffonly=True)
|    | 102|+            else:
|    | 103|+                project._Checkout(dl.commit)
[INFO][02:00:46] Applied 'ShowPatchAction' on 'subcmds/download.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/pager.py
|    |++++| /app/pager.py
|  20|  20| 
|  21|  21| active = False
|  22|  22| 
|    |  23|+
|  23|  24| def RunPager(globalConfig):
|  24|    |-  global active
|    |  25|+    global active
|  25|  26| 
|  26|    |-  if not os.isatty(0) or not os.isatty(1):
|  27|    |-    return
|  28|    |-  pager = _SelectPager(globalConfig)
|  29|    |-  if pager == '' or pager == 'cat':
|  30|    |-    return
|    |  27|+    if not os.isatty(0) or not os.isatty(1):
|    |  28|+        return
|    |  29|+    pager = _SelectPager(globalConfig)
|    |  30|+    if pager == '' or pager == 'cat':
|    |  31|+        return
|  31|  32| 
|  32|    |-  # This process turns into the pager; a child it forks will
|  33|    |-  # do the real processing and output back to the pager. This
|  34|    |-  # is necessary to keep the pager in control of the tty.
|  35|    |-  #
|  36|    |-  try:
|  37|    |-    r, w = os.pipe()
|  38|    |-    pid = os.fork()
|  39|    |-    if not pid:
|  40|    |-      os.dup2(w, 1)
|  41|    |-      os.dup2(w, 2)
|  42|    |-      os.close(r)
|  43|    |-      os.close(w)
|  44|    |-      active = True
|  45|    |-      return
|    |  33|+    # This process turns into the pager; a child it forks will
|    |  34|+    # do the real processing and output back to the pager. This
|    |  35|+    # is necessary to keep the pager in control of the tty.
|    |  36|+    #
|    |  37|+    try:
|    |  38|+        r, w = os.pipe()
|    |  39|+        pid = os.fork()
|    |  40|+        if not pid:
|    |  41|+            os.dup2(w, 1)
|    |  42|+            os.dup2(w, 2)
|    |  43|+            os.close(r)
|    |  44|+            os.close(w)
|    |  45|+            active = True
|    |  46|+            return
|  46|  47| 
|  47|    |-    os.dup2(r, 0)
|  48|    |-    os.close(r)
|  49|    |-    os.close(w)
|    |  48|+        os.dup2(r, 0)
|    |  49|+        os.close(r)
|    |  50|+        os.close(w)
|  50|  51| 
|  51|    |-    _BecomePager(pager)
|  52|    |-  except Exception:
|  53|    |-    print("fatal: cannot start pager '%s'" % pager, file=sys.stderr)
|  54|    |-    sys.exit(255)
|    |  52|+        _BecomePager(pager)
|    |  53|+    except Exception:
|    |  54|+        print("fatal: cannot start pager '%s'" % pager, file=sys.stderr)
|    |  55|+        sys.exit(255)
|    |  56|+
|  55|  57| 
|  56|  58| def _SelectPager(globalConfig):
|  57|  59|   try:
[INFO][02:00:46] Applied 'ShowPatchAction' on 'pager.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/pager.py
|    |++++| /app/pager.py
|  54|  54|     sys.exit(255)
|  55|  55| 
|  56|  56| def _SelectPager(globalConfig):
|  57|    |-  try:
|  58|    |-    return os.environ['GIT_PAGER']
|  59|    |-  except KeyError:
|  60|    |-    pass
|    |  57|+    try:
|    |  58|+        return os.environ['GIT_PAGER']
|    |  59|+    except KeyError:
|    |  60|+        pass
|  61|  61| 
|  62|    |-  pager = globalConfig.GetString('core.pager')
|  63|    |-  if pager:
|  64|    |-    return pager
|    |  62|+    pager = globalConfig.GetString('core.pager')
|    |  63|+    if pager:
|    |  64|+        return pager
|  65|  65| 
|  66|    |-  try:
|  67|    |-    return os.environ['PAGER']
|  68|    |-  except KeyError:
|  69|    |-    pass
|    |  66|+    try:
|    |  67|+        return os.environ['PAGER']
|    |  68|+    except KeyError:
|    |  69|+        pass
|  70|  70| 
|  71|    |-  return 'less'
|    |  71|+    return 'less'
|    |  72|+
|  72|  73| 
|  73|  74| def _BecomePager(pager):
|  74|  75|   # Delaying execution of the pager until we have output
[INFO][02:00:46] Applied 'ShowPatchAction' on 'pager.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/pager.py
|    |++++| /app/pager.py
|  71|  71|   return 'less'
|  72|  72| 
|  73|  73| def _BecomePager(pager):
|  74|    |-  # Delaying execution of the pager until we have output
|  75|    |-  # ready works around a long-standing bug in popularly
|  76|    |-  # available versions of 'less', a better 'more'.
|  77|    |-  #
|  78|    |-  _a, _b, _c = select.select([0], [], [0])
|    |  74|+    # Delaying execution of the pager until we have output
|    |  75|+    # ready works around a long-standing bug in popularly
|    |  76|+    # available versions of 'less', a better 'more'.
|    |  77|+    #
|    |  78|+    _a, _b, _c = select.select([0], [], [0])
|  79|  79| 
|  80|    |-  os.environ['LESS'] = 'FRSX'
|    |  80|+    os.environ['LESS'] = 'FRSX'
|  81|  81| 
|  82|    |-  try:
|  83|    |-    os.execvp(pager, [pager])
|  84|    |-  except OSError:
|  85|    |-    os.execv('/bin/sh', ['sh', '-c', pager])
|    |  82|+    try:
|    |  83|+        os.execvp(pager, [pager])
|    |  84|+    except OSError:
|    |  85|+        os.execv('/bin/sh', ['sh', '-c', pager])
[INFO][02:00:46] Applied 'ShowPatchAction' on 'pager.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/tests/test_wrapper.py
|    |++++| /app/tests/test_wrapper.py
|  18|  18| 
|  19|  19| import wrapper
|  20|  20| 
|    |  21|+
|  21|  22| def fixture(*paths):
|  22|    |-  """Return a path relative to tests/fixtures.
|  23|    |-  """
|  24|    |-  return os.path.join(os.path.dirname(__file__), 'fixtures', *paths)
|    |  23|+    """Return a path relative to tests/fixtures.
|    |  24|+    """
|    |  25|+    return os.path.join(os.path.dirname(__file__), 'fixtures', *paths)
|    |  26|+
|  25|  27| 
|  26|  28| class RepoWrapperUnitTest(unittest.TestCase):
|  27|  29|   """Tests helper functions in the repo wrapper
[INFO][02:00:46] Applied 'ShowPatchAction' on 'tests/test_wrapper.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/tests/test_wrapper.py
|    |++++| /app/tests/test_wrapper.py
|  24|  24|   return os.path.join(os.path.dirname(__file__), 'fixtures', *paths)
|  25|  25| 
|  26|  26| class RepoWrapperUnitTest(unittest.TestCase):
|  27|    |-  """Tests helper functions in the repo wrapper
|  28|    |-  """
|  29|    |-  def setUp(self):
|  30|    |-    """Load the wrapper module every time
|    |  27|+    """Tests helper functions in the repo wrapper
|  31|  28|     """
|  32|    |-    wrapper._wrapper_module = None
|  33|    |-    self.wrapper = wrapper.Wrapper()
|  34|  29| 
|  35|    |-  def test_get_gitc_manifest_dir_no_gitc(self):
|  36|    |-    """
|  37|    |-    Test reading a missing gitc config file
|  38|    |-    """
|  39|    |-    self.wrapper.GITC_CONFIG_FILE = fixture('missing_gitc_config')
|  40|    |-    val = self.wrapper.get_gitc_manifest_dir()
|  41|    |-    self.assertEqual(val, '')
|    |  30|+    def setUp(self):
|    |  31|+        """Load the wrapper module every time
|    |  32|+        """
|    |  33|+        wrapper._wrapper_module = None
|    |  34|+        self.wrapper = wrapper.Wrapper()
|  42|  35| 
|  43|    |-  def test_get_gitc_manifest_dir(self):
|  44|    |-    """
|  45|    |-    Test reading the gitc config file and parsing the directory
|  46|    |-    """
|  47|    |-    self.wrapper.GITC_CONFIG_FILE = fixture('gitc_config')
|  48|    |-    val = self.wrapper.get_gitc_manifest_dir()
|  49|    |-    self.assertEqual(val, '/test/usr/local/google/gitc')
|    |  36|+    def test_get_gitc_manifest_dir_no_gitc(self):
|    |  37|+        """
|    |  38|+        Test reading a missing gitc config file
|    |  39|+        """
|    |  40|+        self.wrapper.GITC_CONFIG_FILE = fixture('missing_gitc_config')
|    |  41|+        val = self.wrapper.get_gitc_manifest_dir()
|    |  42|+        self.assertEqual(val, '')
|  50|  43| 
|  51|    |-  def test_gitc_parse_clientdir_no_gitc(self):
|  52|    |-    """
|  53|    |-    Test parsing the gitc clientdir without gitc running
|  54|    |-    """
|  55|    |-    self.wrapper.GITC_CONFIG_FILE = fixture('missing_gitc_config')
|  56|    |-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/something'), None)
|  57|    |-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/gitc/manifest-rw/test'), 'test')
|    |  44|+    def test_get_gitc_manifest_dir(self):
|    |  45|+        """
|    |  46|+        Test reading the gitc config file and parsing the directory
|    |  47|+        """
|    |  48|+        self.wrapper.GITC_CONFIG_FILE = fixture('gitc_config')
|    |  49|+        val = self.wrapper.get_gitc_manifest_dir()
|    |  50|+        self.assertEqual(val, '/test/usr/local/google/gitc')
|  58|  51| 
|  59|    |-  def test_gitc_parse_clientdir(self):
|  60|    |-    """
|  61|    |-    Test parsing the gitc clientdir
|  62|    |-    """
|  63|    |-    self.wrapper.GITC_CONFIG_FILE = fixture('gitc_config')
|  64|    |-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/something'), None)
|  65|    |-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/gitc/manifest-rw/test'), 'test')
|  66|    |-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/gitc/manifest-rw/test/'), 'test')
|  67|    |-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/gitc/manifest-rw/test/extra'), 'test')
|  68|    |-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/test/usr/local/google/gitc/test'), 'test')
|  69|    |-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/test/usr/local/google/gitc/test/'), 'test')
|  70|    |-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/test/usr/local/google/gitc/test/extra'), 'test')
|  71|    |-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/gitc/manifest-rw/'), None)
|  72|    |-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/test/usr/local/google/gitc/'), None)
|    |  52|+    def test_gitc_parse_clientdir_no_gitc(self):
|    |  53|+        """
|    |  54|+        Test parsing the gitc clientdir without gitc running
|    |  55|+        """
|    |  56|+        self.wrapper.GITC_CONFIG_FILE = fixture('missing_gitc_config')
|    |  57|+        self.assertEqual(self.wrapper.gitc_parse_clientdir('/something'), None)
|    |  58|+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
|    |  59|+            '/gitc/manifest-rw/test'), 'test')
|    |  60|+
|    |  61|+    def test_gitc_parse_clientdir(self):
|    |  62|+        """
|    |  63|+        Test parsing the gitc clientdir
|    |  64|+        """
|    |  65|+        self.wrapper.GITC_CONFIG_FILE = fixture('gitc_config')
|    |  66|+        self.assertEqual(self.wrapper.gitc_parse_clientdir('/something'), None)
|    |  67|+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
|    |  68|+            '/gitc/manifest-rw/test'), 'test')
|    |  69|+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
|    |  70|+            '/gitc/manifest-rw/test/'), 'test')
|    |  71|+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
|    |  72|+            '/gitc/manifest-rw/test/extra'), 'test')
|    |  73|+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
|    |  74|+            '/test/usr/local/google/gitc/test'), 'test')
|    |  75|+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
|    |  76|+            '/test/usr/local/google/gitc/test/'), 'test')
|    |  77|+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
|    |  78|+            '/test/usr/local/google/gitc/test/extra'), 'test')
|    |  79|+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
|    |  80|+            '/gitc/manifest-rw/'), None)
|    |  81|+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
|    |  82|+            '/test/usr/local/google/gitc/'), None)
|  73|  83| 
|  74|  84| if __name__ == '__main__':
|  75|  85|   unittest.main()
[INFO][02:00:46] Applied 'ShowPatchAction' on 'tests/test_wrapper.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/tests/test_wrapper.py
|    |++++| /app/tests/test_wrapper.py
|  72|  72|     self.assertEqual(self.wrapper.gitc_parse_clientdir('/test/usr/local/google/gitc/'), None)
|  73|  73| 
|  74|  74| if __name__ == '__main__':
|  75|    |-  unittest.main()
|    |  75|+    unittest.main()
[INFO][02:00:46] Applied 'ShowPatchAction' on 'tests/test_wrapper.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/main.py
|    |++++| /app/main.py
|  25|  25| 
|  26|  26| from pyversion import is_python3
|  27|  27| if is_python3():
|  28|    |-  import urllib.request
|    |  28|+    import urllib.request
|  29|  29| else:
|  30|    |-  import urllib2
|  31|    |-  urllib = imp.new_module('urllib')
|  32|    |-  urllib.request = urllib2
|    |  30|+    import urllib2
|    |  31|+    urllib = imp.new_module('urllib')
|    |  32|+    urllib.request = urllib2
|  33|  33| 
|  34|  34| try:
|  35|  35|   import kerberos
[INFO][02:00:46] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/main.py
|    |++++| /app/main.py
|  32|  32|   urllib.request = urllib2
|  33|  33| 
|  34|  34| try:
|  35|    |-  import kerberos
|    |  35|+    import kerberos
|  36|  36| except ImportError:

|  37|    |-  kerberos = None
|    |  37|+    kerberos = None
|  38|  38| 
|  39|  39| from color import SetDefaultColoring
|  40|  40| from trace import SetTrace
[INFO][02:00:46] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/main.py
|    |++++| /app/main.py
|  60|  60| from subcmds import all_commands
|  61|  61| 
|  62|  62| if not is_python3():
|  63|    |-  # pylint:disable=W0622
|  64|    |-  input = raw_input
|  65|    |-  # pylint:enable=W0622
|    |  63|+    # pylint:disable=W0622
|    |  64|+    input = raw_input
|    |  65|+    # pylint:enable=W0622
|  66|  66| 
|  67|  67| global_options = optparse.OptionParser(
|  68|  68|                  usage="repo [-p|--paginate|--no-pager] COMMAND [ARGS]"
[INFO][02:00:46] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.

|----|    | /app/main.py
|    |++++| /app/main.py
|  86|  86|                           dest='show_version', action='store_true',
|  87|  87|                           help='display this version of repo')
|  88|  88| 
|    |  89|+
|  89|  90| class _Repo(object):
|  90|    |-  def __init__(self, repodir):
|  91|    |-    self.repodir = repodir
|  92|    |-    self.commands = all_commands
|  93|    |-    # add 'branch' as an alias for 'branches'
|  94|    |-    all_commands['branch'] = all_commands['branches']
|  95|    |-
|  96|    |-  def _Run(self, argv):
|  97|    |-    result = 0
|  98|    |-    name = None
|  99|    |-    glob = []
| 100|    |-
| 101|    |-    for i in range(len(argv)):
| 102|    |-      if not argv[i].startswith('-'):
| 103|    |-        name = argv[i]
| 104|    |-        if i > 0:
| 105|    |-          glob = argv[:i]
| 106|    |-        argv = argv[i + 1:]
| 107|    |-        break
| 108|    |-    if not name:
| 109|    |-      glob = argv
| 110|    |-      name = 'help'
| 111|    |-      argv = []
| 112|    |-    gopts, _gargs = global_options.parse_args(glob)
| 113|    |-
| 114|    |-    if gopts.trace:
| 115|    |-      SetTrace()
| 116|    |-    if gopts.show_version:
| 117|    |-      if name == 'help':
| 118|    |-        name = 'version'
| 119|    |-      else:
| 120|    |-        print('fatal: invalid usage of --version', file=sys.stderr)
| 121|    |-        return 1
| 122|    |-
| 123|    |-    SetDefaultColoring(gopts.color)
| 124|    |-
| 125|    |-    try:
| 126|    |-      cmd = self.commands[name]
| 127|    |-    except KeyError:
| 128|    |-      print("repo: '%s' is not a repo command.  See 'repo help'." % name,
| 129|    |-            file=sys.stderr)
| 130|    |-      return 1
| 131|    |-
| 132|    |-    cmd.repodir = self.repodir
| 133|    |-    cmd.manifest = XmlManifest(cmd.repodir)
| 134|    |-    cmd.gitc_manifest = None
| 135|    |-    gitc_client_name = gitc_utils.parse_clientdir(os.getcwd())
| 136|    |-    if gitc_client_name:
| 137|    |-      cmd.gitc_manifest = GitcManifest(cmd.repodir, gitc_client_name)
| 138|    |-      cmd.manifest.isGitcClient = True
| 139|    |-
| 140|    |-    Editor.globalConfig = cmd.manifest.globalConfig
| 141|    |-
| 142|    |-    if not isinstance(cmd, MirrorSafeCommand) and cmd.manifest.IsMirror:
| 143|    |-      print("fatal: '%s' requires a working directory" % name,
| 144|    |-            file=sys.stderr)
| 145|    |-      return 1
| 146|    |-
| 147|    |-    if isinstance(cmd, GitcAvailableCommand) and not gitc_utils.get_gitc_manifest_dir():
| 148|    |-      print("fatal: '%s' requires GITC to be available" % name,
| 149|    |-            file=sys.stderr)
| 150|    |-      return 1
| 151|    |-
| 152|    |-    if isinstance(cmd, GitcClientCommand) and not gitc_client_name:
| 153|    |-      print("fatal: '%s' requires a GITC client" % name,
| 154|    |-            file=sys.stderr)
| 155|    |-      return 1
| 156|    |-
| 157|    |-    try:
| 158|    |-      copts, cargs = cmd.OptionParser.parse_args(argv)
| 159|    |-      copts = cmd.ReadEnvironmentOptions(copts)
| 160|    |-    except NoManifestException as e:
| 161|    |-      print('error: in `%s`: %s' % (' '.join([name] + argv), str(e)),
| 162|    |-        file=sys.stderr)
| 163|    |-      print('error: manifest missing or unreadable -- please run init',
| 164|    |-            file=sys.stderr)
| 165|    |-      return 1
| 166|    |-
| 167|    |-    if not gopts.no_pager and not isinstance(cmd, InteractiveCommand):
| 168|    |-      config = cmd.manifest.globalConfig
| 169|    |-      if gopts.pager:
| 170|    |-        use_pager = True
| 171|    |-      else:
| 172|    |-        use_pager = config.GetBoolean('pager.%s' % name)
| 173|    |-        if use_pager is None:
| 174|    |-          use_pager = cmd.WantPager(copts)
| 175|    |-      if use_pager:
| 176|    |-        RunPager(config)
| 177|    |-
| 178|    |-    start = time.time()
| 179|    |-    try:
| 180|    |-      result = cmd.Execute(copts, cargs)
| 181|    |-    except (DownloadError, ManifestInvalidRevisionError,
| 182|    |-        NoManifestException) as e:
| 183|    |-      print('error: in `%s`: %s' % (' '.join([name] + argv), str(e)),
| 184|    |-        file=sys.stderr)
| 185|    |-      if isinstance(e, NoManifestException):
| 186|    |-        print('error: manifest missing or unreadable -- please run init',
| 187|    |-              file=sys.stderr)
| 188|    |-      result = 1
| 189|    |-    except NoSuchProjectError as e:
| 190|    |-      if e.name:
| 191|    |-        print('error: project %s not found' % e.name, file=sys.stderr)
| 192|    |-      else:
| 193|    |-        print('error: no project in current directory', file=sys.stderr)
| 194|    |-      result = 1
| 195|    |-    except InvalidProjectGroupsError as e:
| 196|    |-      if e.name:
| 197|    |-        print('error: project group must be enabled for project %s' % e.name, file=sys.stderr)
| 198|    |-      else:
| 199|    |-        print('error: project group must be enabled for the project in the current directory', file=sys.stderr)
| 200|    |-      result = 1
| 201|    |-    finally:
| 202|    |-      elapsed = time.time() - start
| 203|    |-      hours, remainder = divmod(elapsed, 3600)
| 204|    |-      minutes, seconds = divmod(remainder, 60)
| 205|    |-      if gopts.time:
| 206|    |-        if hours == 0:
| 207|    |-          print('real\t%dm%.3fs' % (minutes, seconds), file=sys.stderr)
| 208|    |-        else:
| 209|    |-          print('real\t%dh%dm%.3fs' % (hours, minutes, seconds),
| 210|    |-                file=sys.stderr)
| 211|    |-
| 212|    |-    return result
|    |  91|+
|    |  92|+    def __init__(self, repodir):
|    |  93|+        self.repodir = repodir
|    |  94|+        self.commands = all_commands
|    |  95|+        # add 'branch' as an alias for 'branches'
|    |  96|+        all_commands['branch'] = all_commands['branches']
|    |  97|+
|    |  98|+    def _Run(self, argv):
|    |  99|+        result = 0
|    | 100|+        name = None
|    | 101|+        glob = []
|    | 102|+
|    | 103|+        for i in range(len(argv)):
|    | 104|+            if not argv[i].startswith('-'):
|    | 105|+                name = argv[i]
|    | 106|+                if i > 0:
|    | 107|+                    glob = argv[:i]
|    | 108|+                argv = argv[i + 1:]
|    | 109|+                break
|    | 110|+        if not name:
|    | 111|+            glob = argv
|    | 112|+            name = 'help'
|    | 113|+            argv = []
|    | 114|+        gopts, _gargs = global_options.parse_args(glob)
|    | 115|+
|    | 116|+        if gopts.trace:
|    | 117|+            SetTrace()
|    | 118|+        if gopts.show_version:
|    | 119|+            if name == 'help':
|    | 120|+                name = 'version'
|    | 121|+            else:
|    | 122|+                print('fatal: invalid usage of --version', file=sys.stderr)
|    | 123|+                return 1
|    | 124|+
|    | 125|+        SetDefaultColoring(gopts.color)
|    | 126|+
|    | 127|+        try:
|    | 128|+            cmd = self.commands[name]
|    | 129|+        except KeyError:
|    | 130|+            print("repo: '%s' is not a repo command.  See 'repo help'." % name,
|    | 131|+                  file=sys.stderr)
|    | 132|+            return 1
|    | 133|+
|    | 134|+        cmd.repodir = self.repodir
|    | 135|+        cmd.manifest = XmlManifest(cmd.repodir)
|    | 136|+        cmd.gitc_manifest = None
|    | 137|+        gitc_client_name = gitc_utils.parse_clientdir(os.getcwd())
|    | 138|+        if gitc_client_name:
|    | 139|+            cmd.gitc_manifest = GitcManifest(cmd.repodir, gitc_client_name)
|    | 140|+            cmd.manifest.isGitcClient = True
|    | 141|+
|    | 142|+        Editor.globalConfig = cmd.manifest.globalConfig
|    | 143|+
|    | 144|+        if not isinstance(cmd, MirrorSafeCommand) and cmd.manifest.IsMirror:
|    | 145|+            print("fatal: '%s' requires a working directory" % name,
|    | 146|+                  file=sys.stderr)
|    | 147|+            return 1
|    | 148|+
|    | 149|+        if isinstance(cmd, GitcAvailableCommand) and not gitc_utils.get_gitc_manifest_dir():
|    | 150|+            print("fatal: '%s' requires GITC to be available" % name,
|    | 151|+                  file=sys.stderr)
|    | 152|+            return 1
|    | 153|+
|    | 154|+        if isinstance(cmd, GitcClientCommand) and not gitc_client_name:
|    | 155|+            print("fatal: '%s' requires a GITC client" % name,
|    | 156|+                  file=sys.stderr)
|    | 157|+            return 1
|    | 158|+
|    | 159|+        try:
|    | 160|+            copts, cargs = cmd.OptionParser.parse_args(argv)
|    | 161|+            copts = cmd.ReadEnvironmentOptions(copts)
|    | 162|+        except NoManifestException as e:
|    | 163|+            print('error: in `%s`: %s' % (' '.join([name] + argv), str(e)),
|    | 164|+                  file=sys.stderr)
|    | 165|+            print('error: manifest missing or unreadable -- please run init',
|    | 166|+                  file=sys.stderr)
|    | 167|+            return 1
|    | 168|+
|    | 169|+        if not gopts.no_pager and not isinstance(cmd, InteractiveCommand):
|    | 170|+            config = cmd.manifest.globalConfig
|    | 171|+            if gopts.pager:
|    | 172|+                use_pager = True
|    | 173|+            else:
|    | 174|+                use_pager = config.GetBoolean('pager.%s' % name)
|    | 175|+                if use_pager is None:
|    | 176|+                    use_pager = cmd.WantPager(copts)
|    | 177|+            if use_pager:
|    | 178|+                RunPager(config)
|    | 179|+
|    | 180|+        start = time.time()
|    | 181|+        try:
|    | 182|+            result = cmd.Execute(copts, cargs)
|    | 183|+        except (DownloadError, ManifestInvalidRevisionError,
|    | 184|+                NoManifestException) as e:
|    | 185|+            print('error: in `%s`: %s' % (' '.join([name] + argv), str(e)),
|    | 186|+                  file=sys.stderr)
|    | 187|+            if isinstance(e, NoManifestException):
|    | 188|+                print('error: manifest missing or unreadable -- please run init',
|    | 189|+                      file=sys.stderr)
|    | 190|+            result = 1
|    | 191|+        except NoSuchProjectError as e:
|    | 192|+            if e.name:
|    | 193|+                print('error: project %s not found' % e.name, file=sys.stderr)
|    | 194|+            else:
|    | 195|+                print('error: no project in current directory', file=sys.stderr)
|    | 196|+            result = 1
|    | 197|+        except InvalidProjectGroupsError as e:
|    | 198|+            if e.name:
|    | 199|+                print('error: project group must be enabled for project %s' %
|    | 200|+                      e.name, file=sys.stderr)
|    | 201|+            else:
|    | 202|+                print(
|    | 203|+                    'error: project group must be enabled for the project in the current directory', file=sys.stderr)
|    | 204|+            result = 1
|    | 205|+        finally:
|    | 206|+            elapsed = time.time() - start
|    | 207|+            hours, remainder = divmod(elapsed, 3600)
|    | 208|+            minutes, seconds = divmod(remainder, 60)
|    | 209|+            if gopts.time:
|    | 210|+                if hours == 0:
|    | 211|+                    print('real\t%dm%.3fs' %
|    | 212|+                          (minutes, seconds), file=sys.stderr)
|    | 213|+                else:
|    | 214|+                    print('real\t%dh%dm%.3fs' % (hours, minutes, seconds),
|    | 215|+                          file=sys.stderr)
|    | 216|+
|    | 217|+        return result
| 213| 218| 
| 214| 219| 
| 215| 220| def _MyRepoPath():
[INFO][02:00:46] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/main.py
|    |++++| /app/main.py
| 213| 213| 
| 214| 214| 
| 215| 215| def _MyRepoPath():
| 216|    |-  return os.path.dirname(__file__)
|    | 216|+    return os.path.dirname(__file__)
| 217| 217| 
| 218| 218| 
| 219| 219| def _CheckWrapperVersion(ver, repo_path):
[INFO][02:00:47] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/main.py
|    |++++| /app/main.py
| 217| 217| 
| 218| 218| 
| 219| 219| def _CheckWrapperVersion(ver, repo_path):
| 220|    |-  if not repo_path:
| 221|    |-    repo_path = '~/bin/repo'
| 222|    |-
| 223|    |-  if not ver:
| 224|    |-    print('no --wrapper-version argument', file=sys.stderr)
| 225|    |-    sys.exit(1)
| 226|    |-
| 227|    |-  exp = Wrapper().VERSION
| 228|    |-  ver = tuple(map(int, ver.split('.')))
| 229|    |-  if len(ver) == 1:
| 230|    |-    ver = (0, ver[0])
| 231|    |-
| 232|    |-  exp_str = '.'.join(map(str, exp))
| 233|    |-  if exp[0] > ver[0] or ver < (0, 4):
| 234|    |-    print("""
|    | 220|+    if not repo_path:
|    | 221|+        repo_path = '~/bin/repo'
|    | 222|+
|    | 223|+    if not ver:
|    | 224|+        print('no --wrapper-version argument', file=sys.stderr)
|    | 225|+        sys.exit(1)
|    | 226|+
|    | 227|+    exp = Wrapper().VERSION
|    | 228|+    ver = tuple(map(int, ver.split('.')))
|    | 229|+    if len(ver) == 1:
|    | 230|+        ver = (0, ver[0])
|    | 231|+
|    | 232|+    exp_str = '.'.join(map(str, exp))
|    | 233|+    if exp[0] > ver[0] or ver < (0, 4):
|    | 234|+        print("""
| 235| 235| !!! A new repo command (%5s) is available.    !!!
| 236| 236| !!! You must upgrade before you can continue:   !!!
| 237| 237| 
[INFO][02:00:47] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/main.py
|    |++++| /app/main.py
| 237| 237| 
| 238| 238|     cp %s %s
| 239| 239| """ % (exp_str, WrapperPath(), repo_path), file=sys.stderr)
| 240|    |-    sys.exit(1)
| 241|    |-
| 242|    |-  if exp > ver:
| 243|    |-    print("""
|    | 240|+        sys.exit(1)
|    | 241|+
|    | 242|+    if exp > ver:
|    | 243|+        print("""
| 244| 244| ... A new repo command (%5s) is available.
| 245| 245| ... You should upgrade soon:
| 246| 246| 
[INFO][02:00:47] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/main.py
|    |++++| /app/main.py
| 247| 247|     cp %s %s
| 248| 248| """ % (exp_str, WrapperPath(), repo_path), file=sys.stderr)
| 249| 249| 
|    | 250|+
| 250| 251| def _CheckRepoDir(repo_dir):
| 251|    |-  if not repo_dir:
| 252|    |-    print('no --repo-dir argument', file=sys.stderr)
| 253|    |-    sys.exit(1)
|    | 252|+    if not repo_dir:
|    | 253|+        print('no --repo-dir argument', file=sys.stderr)
|    | 254|+        sys.exit(1)
|    | 255|+
| 254| 256| 
| 255| 257| def _PruneOptions(argv, opt):
| 256| 258|   i = 0
[INFO][02:00:47] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/main.py
|    |++++| /app/main.py
| 253| 253|     sys.exit(1)
| 254| 254| 
| 255| 255| def _PruneOptions(argv, opt):
| 256|    |-  i = 0
| 257|    |-  while i < len(argv):
| 258|    |-    a = argv[i]
| 259|    |-    if a == '--':
| 260|    |-      break
| 261|    |-    if a.startswith('--'):
| 262|    |-      eq = a.find('=')
| 263|    |-      if eq > 0:
| 264|    |-        a = a[0:eq]
| 265|    |-    if not opt.has_option(a):
| 266|    |-      del argv[i]
| 267|    |-      continue
| 268|    |-    i += 1
|    | 256|+    i = 0
|    | 257|+    while i < len(argv):
|    | 258|+        a = argv[i]
|    | 259|+        if a == '--':
|    | 260|+            break
|    | 261|+        if a.startswith('--'):
|    | 262|+            eq = a.find('=')
|    | 263|+            if eq > 0:
|    | 264|+                a = a[0:eq]
|    | 265|+        if not opt.has_option(a):
|    | 266|+            del argv[i]
|    | 267|+            continue
|    | 268|+        i += 1
| 269| 269| 
| 270| 270| _user_agent = None
| 271| 271| 
[INFO][02:00:47] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/main.py
|    |++++| /app/main.py
| 269| 269| 
| 270| 270| _user_agent = None
| 271| 271| 
|    | 272|+
| 272| 273| def _UserAgent():
| 273|    |-  global _user_agent
| 274|    |-
| 275|    |-  if _user_agent is None:
| 276|    |-    py_version = sys.version_info
| 277|    |-
| 278|    |-    os_name = sys.platform
| 279|    |-    if os_name == 'linux2':
| 280|    |-      os_name = 'Linux'
| 281|    |-    elif os_name == 'win32':
| 282|    |-      os_name = 'Win32'
| 283|    |-    elif os_name == 'cygwin':
| 284|    |-      os_name = 'Cygwin'
| 285|    |-    elif os_name == 'darwin':
| 286|    |-      os_name = 'Darwin'
| 287|    |-
| 288|    |-    p = GitCommand(
| 289|    |-      None, ['describe', 'HEAD'],
| 290|    |-      cwd = _MyRepoPath(),
| 291|    |-      capture_stdout = True)
| 292|    |-    if p.Wait() == 0:
| 293|    |-      repo_version = p.stdout
| 294|    |-      if len(repo_version) > 0 and repo_version[-1] == '\n':
| 295|    |-        repo_version = repo_version[0:-1]
| 296|    |-      if len(repo_version) > 0 and repo_version[0] == 'v':
| 297|    |-        repo_version = repo_version[1:]
| 298|    |-    else:
| 299|    |-      repo_version = 'unknown'
| 300|    |-
| 301|    |-    _user_agent = 'git-repo/%s (%s) git/%s Python/%d.%d.%d' % (
| 302|    |-      repo_version,
| 303|    |-      os_name,
| 304|    |-      '.'.join(map(str, git.version_tuple())),
| 305|    |-      py_version[0], py_version[1], py_version[2])
| 306|    |-  return _user_agent
|    | 274|+    global _user_agent
|    | 275|+
|    | 276|+    if _user_agent is None:
|    | 277|+        py_version = sys.version_info
|    | 278|+
|    | 279|+        os_name = sys.platform
|    | 280|+        if os_name == 'linux2':
|    | 281|+            os_name = 'Linux'
|    | 282|+        elif os_name == 'win32':
|    | 283|+            os_name = 'Win32'
|    | 284|+        elif os_name == 'cygwin':
|    | 285|+            os_name = 'Cygwin'
|    | 286|+        elif os_name == 'darwin':
|    | 287|+            os_name = 'Darwin'
|    | 288|+
|    | 289|+        p = GitCommand(
|    | 290|+          None, ['describe', 'HEAD'],
|    | 291|+          cwd=_MyRepoPath(),
|    | 292|+          capture_stdout=True)
|    | 293|+        if p.Wait() == 0:
|    | 294|+            repo_version = p.stdout
|    | 295|+            if len(repo_version) > 0 and repo_version[-1] == '\n':
|    | 296|+                repo_version = repo_version[0:-1]
|    | 297|+            if len(repo_version) > 0 and repo_version[0] == 'v':
|    | 298|+                repo_version = repo_version[1:]
|    | 299|+        else:
|    | 300|+            repo_version = 'unknown'
|    | 301|+
|    | 302|+        _user_agent = 'git-repo/%s (%s) git/%s Python/%d.%d.%d' % (
|    | 303|+          repo_version,
|    | 304|+          os_name,
|    | 305|+          '.'.join(map(str, git.version_tuple())),
|    | 306|+          py_version[0], py_version[1], py_version[2])
|    | 307|+    return _user_agent
|    | 308|+
| 307| 309| 
| 308| 310| class _UserAgentHandler(urllib.request.BaseHandler):
| 309| 311|   def http_request(self, req):
[INFO][02:00:47] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/main.py
|    |++++| /app/main.py
| 306| 306|   return _user_agent
| 307| 307| 
| 308| 308| class _UserAgentHandler(urllib.request.BaseHandler):
| 309|    |-  def http_request(self, req):
| 310|    |-    req.add_header('User-Agent', _UserAgent())
| 311|    |-    return req
| 312|    |-
| 313|    |-  def https_request(self, req):
| 314|    |-    req.add_header('User-Agent', _UserAgent())
| 315|    |-    return req
|    | 309|+
|    | 310|+    def http_request(self, req):
|    | 311|+        req.add_header('User-Agent', _UserAgent())
|    | 312|+        return req
|    | 313|+
|    | 314|+    def https_request(self, req):
|    | 315|+        req.add_header('User-Agent', _UserAgent())
|    | 316|+        return req
|    | 317|+
| 316| 318| 
| 317| 319| def _AddPasswordFromUserInput(handler, msg, req):
| 318| 320|   # If repo could not find auth info from netrc, try to get it from user input

[INFO][02:00:47] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/main.py
|    |++++| /app/main.py
| 315| 315|     return req
| 316| 316| 
| 317| 317| def _AddPasswordFromUserInput(handler, msg, req):
| 318|    |-  # If repo could not find auth info from netrc, try to get it from user input
| 319|    |-  url = req.get_full_url()
| 320|    |-  user, password = handler.passwd.find_user_password(None, url)
| 321|    |-  if user is None:
| 322|    |-    print(msg)
|    | 318|+    # If repo could not find auth info from netrc, try to get it from user
|    | 319|+    # input
|    | 320|+    url = req.get_full_url()
|    | 321|+    user, password = handler.passwd.find_user_password(None, url)
|    | 322|+    if user is None:
|    | 323|+        print(msg)
|    | 324|+        try:
|    | 325|+            user = input('User: ')
|    | 326|+            password = getpass.getpass()
|    | 327|+        except KeyboardInterrupt:
|    | 328|+            return
|    | 329|+        handler.passwd.add_password(None, url, user, password)
|    | 330|+
|    | 331|+
|    | 332|+class _BasicAuthHandler(urllib.request.HTTPBasicAuthHandler):
|    | 333|+
|    | 334|+    def http_error_401(self, req, fp, code, msg, headers):
|    | 335|+        _AddPasswordFromUserInput(self, msg, req)
|    | 336|+        return urllib.request.HTTPBasicAuthHandler.http_error_401(
|    | 337|+          self, req, fp, code, msg, headers)
|    | 338|+
|    | 339|+    def http_error_auth_reqed(self, authreq, host, req, headers):
|    | 340|+        try:
|    | 341|+            old_add_header = req.add_header
|    | 342|+
|    | 343|+            def _add_header(name, val):
|    | 344|+                val = val.replace('\n', '')
|    | 345|+                old_add_header(name, val)
|    | 346|+            req.add_header = _add_header
|    | 347|+            return urllib.request.AbstractBasicAuthHandler.http_error_auth_reqed(
|    | 348|+              self, authreq, host, req, headers)
|    | 349|+        except:
|    | 350|+            reset = getattr(self, 'reset_retry_count', None)
|    | 351|+            if reset is not None:
|    | 352|+                reset()
|    | 353|+            elif getattr(self, 'retried', None):
|    | 354|+                self.retried = 0
|    | 355|+            raise
|    | 356|+
|    | 357|+
|    | 358|+class _DigestAuthHandler(urllib.request.HTTPDigestAuthHandler):
|    | 359|+
|    | 360|+    def http_error_401(self, req, fp, code, msg, headers):
|    | 361|+        _AddPasswordFromUserInput(self, msg, req)
|    | 362|+        return urllib.request.HTTPDigestAuthHandler.http_error_401(
|    | 363|+          self, req, fp, code, msg, headers)
|    | 364|+
|    | 365|+    def http_error_auth_reqed(self, auth_header, host, req, headers):
|    | 366|+        try:
|    | 367|+            old_add_header = req.add_header
|    | 368|+
|    | 369|+            def _add_header(name, val):
|    | 370|+                val = val.replace('\n', '')
|    | 371|+                old_add_header(name, val)
|    | 372|+            req.add_header = _add_header
|    | 373|+            return urllib.request.AbstractDigestAuthHandler.http_error_auth_reqed(
|    | 374|+              self, auth_header, host, req, headers)
|    | 375|+        except:
|    | 376|+            reset = getattr(self, 'reset_retry_count', None)
|    | 377|+            if reset is not None:
|    | 378|+                reset()
|    | 379|+            elif getattr(self, 'retried', None):
|    | 380|+                self.retried = 0
|    | 381|+            raise
|    | 382|+
|    | 383|+
|    | 384|+class _KerberosAuthHandler(urllib.request.BaseHandler):
|    | 385|+
|    | 386|+    def __init__(self):
|    | 387|+        self.retried = 0
|    | 388|+        self.context = None
|    | 389|+        self.handler_order = urllib.request.BaseHandler.handler_order - 50
|    | 390|+
|    | 391|+    def http_error_401(self, req, fp, code, msg, headers):  # pylint:disable=unused-argument
|    | 392|+        host = req.get_host()
|    | 393|+        retry = self.http_error_auth_reqed(
|    | 394|+            'www-authenticate', host, req, headers)
|    | 395|+        return retry
|    | 396|+
|    | 397|+    def http_error_auth_reqed(self, auth_header, host, req, headers):
|    | 398|+        try:
|    | 399|+            spn = "HTTP@%s" % host
|    | 400|+            authdata = self._negotiate_get_authdata(auth_header, headers)
|    | 401|+
|    | 402|+            if self.retried > 3:
|    | 403|+                raise urllib.request.HTTPError(req.get_full_url(), 401,
|    | 404|+                                               "Negotiate auth failed", headers, None)
|    | 405|+            else:
|    | 406|+                self.retried += 1
|    | 407|+
|    | 408|+            neghdr = self._negotiate_get_svctk(spn, authdata)
|    | 409|+            if neghdr is None:
|    | 410|+                return None
|    | 411|+
|    | 412|+            req.add_unredirected_header('Authorization', neghdr)
|    | 413|+            response = self.parent.open(req)
|    | 414|+
|    | 415|+            srvauth = self._negotiate_get_authdata(
|    | 416|+                auth_header, response.info())
|    | 417|+            if self._validate_response(srvauth):
|    | 418|+                return response
|    | 419|+        except kerberos.GSSError:
|    | 420|+            return None
|    | 421|+        except:
|    | 422|+            self.reset_retry_count()
|    | 423|+            raise
|    | 424|+        finally:
|    | 425|+            self._clean_context()
|    | 426|+
|    | 427|+    def reset_retry_count(self):
|    | 428|+        self.retried = 0
|    | 429|+
|    | 430|+    def _negotiate_get_authdata(self, auth_header, headers):
|    | 431|+        authhdr = headers.get(auth_header, None)
|    | 432|+        if authhdr is not None:
|    | 433|+            for mech_tuple in authhdr.split(","):
|    | 434|+                mech, __, authdata = mech_tuple.strip().partition(" ")
|    | 435|+                if mech.lower() == "negotiate":
|    | 436|+                    return authdata.strip()
|    | 437|+        return None
|    | 438|+
|    | 439|+    def _negotiate_get_svctk(self, spn, authdata):
|    | 440|+        if authdata is None:
|    | 441|+            return None
|    | 442|+
|    | 443|+        result, self.context = kerberos.authGSSClientInit(spn)
|    | 444|+        if result < kerberos.AUTH_GSS_COMPLETE:
|    | 445|+            return None
|    | 446|+
|    | 447|+        result = kerberos.authGSSClientStep(self.context, authdata)
|    | 448|+        if result < kerberos.AUTH_GSS_CONTINUE:
|    | 449|+            return None
|    | 450|+
|    | 451|+        response = kerberos.authGSSClientResponse(self.context)
|    | 452|+        return "Negotiate %s" % response
|    | 453|+
|    | 454|+    def _validate_response(self, authdata):
|    | 455|+        if authdata is None:
|    | 456|+            return None
|    | 457|+        result = kerberos.authGSSClientStep(self.context, authdata)
|    | 458|+        if result == kerberos.AUTH_GSS_COMPLETE:
|    | 459|+            return True
|    | 460|+        return None
|    | 461|+
|    | 462|+    def _clean_context(self):
|    | 463|+        if self.context is not None:
|    | 464|+            kerberos.authGSSClientClean(self.context)
|    | 465|+            self.context = None
|    | 466|+
|    | 467|+
|    | 468|+def init_http():
|    | 469|+    handlers = [_UserAgentHandler()]
|    | 470|+
|    | 471|+    mgr = urllib.request.HTTPPasswordMgrWithDefaultRealm()
| 323| 472|     try:
| 324|    |-      user = input('User: ')
| 325|    |-      password = getpass.getpass()
|    | 473|+        n = netrc.netrc()
|    | 474|+        for host in n.hosts:
|    | 475|+            p = n.hosts[host]
|    | 476|+            mgr.add_password(p[1], 'http://%s/' % host, p[0], p[2])
|    | 477|+            mgr.add_password(p[1], 'https://%s/' % host, p[0], p[2])
|    | 478|+    except netrc.NetrcParseError:
|    | 479|+        pass
|    | 480|+    except IOError:
|    | 481|+        pass
|    | 482|+    handlers.append(_BasicAuthHandler(mgr))
|    | 483|+    handlers.append(_DigestAuthHandler(mgr))
|    | 484|+    if kerberos:
|    | 485|+        handlers.append(_KerberosAuthHandler())
|    | 486|+
|    | 487|+    if 'http_proxy' in os.environ:
|    | 488|+        url = os.environ['http_proxy']
|    | 489|+        handlers.append(urllib.request.ProxyHandler(
|    | 490|+            {'http': url, 'https': url}))
|    | 491|+    if 'REPO_CURL_VERBOSE' in os.environ:
|    | 492|+        handlers.append(urllib.request.HTTPHandler(debuglevel=1))
|    | 493|+        handlers.append(urllib.request.HTTPSHandler(debuglevel=1))
|    | 494|+    urllib.request.install_opener(urllib.request.build_opener(*handlers))
|    | 495|+
|    | 496|+
|    | 497|+def _Main(argv):
|    | 498|+    result = 0
|    | 499|+
|    | 500|+    opt = optparse.OptionParser(usage="repo wrapperinfo -- ...")
|    | 501|+    opt.add_option("--repo-dir", dest="repodir",
|    | 502|+                   help="path to .repo/")
|    | 503|+    opt.add_option("--wrapper-version", dest="wrapper_version",
|    | 504|+                   help="version of the wrapper script")
|    | 505|+    opt.add_option("--wrapper-path", dest="wrapper_path",
|    | 506|+                   help="location of the wrapper script")
|    | 507|+    _PruneOptions(argv, opt)
|    | 508|+    opt, argv = opt.parse_args(argv)
|    | 509|+
|    | 510|+    _CheckWrapperVersion(opt.wrapper_version, opt.wrapper_path)
|    | 511|+    _CheckRepoDir(opt.repodir)
|    | 512|+
|    | 513|+    Version.wrapper_version = opt.wrapper_version
|    | 514|+    Version.wrapper_path = opt.wrapper_path
|    | 515|+
|    | 516|+    repo = _Repo(opt.repodir)
|    | 517|+    try:
|    | 518|+        try:
|    | 519|+            init_ssh()
|    | 520|+            init_http()
|    | 521|+            result = repo._Run(argv) or 0
|    | 522|+        finally:
|    | 523|+            close_ssh()
| 326| 524|     except KeyboardInterrupt:
| 327|    |-      return
| 328|    |-    handler.passwd.add_password(None, url, user, password)
| 329|    |-
| 330|    |-class _BasicAuthHandler(urllib.request.HTTPBasicAuthHandler):
| 331|    |-  def http_error_401(self, req, fp, code, msg, headers):
| 332|    |-    _AddPasswordFromUserInput(self, msg, req)
| 333|    |-    return urllib.request.HTTPBasicAuthHandler.http_error_401(
| 334|    |-      self, req, fp, code, msg, headers)
| 335|    |-
| 336|    |-  def http_error_auth_reqed(self, authreq, host, req, headers):
| 337|    |-    try:
| 338|    |-      old_add_header = req.add_header
| 339|    |-      def _add_header(name, val):
| 340|    |-        val = val.replace('\n', '')
| 341|    |-        old_add_header(name, val)
| 342|    |-      req.add_header = _add_header
| 343|    |-      return urllib.request.AbstractBasicAuthHandler.http_error_auth_reqed(
| 344|    |-        self, authreq, host, req, headers)
| 345|    |-    except:
| 346|    |-      reset = getattr(self, 'reset_retry_count', None)
| 347|    |-      if reset is not None:
| 348|    |-        reset()
| 349|    |-      elif getattr(self, 'retried', None):
| 350|    |-        self.retried = 0
| 351|    |-      raise
| 352|    |-
| 353|    |-class _DigestAuthHandler(urllib.request.HTTPDigestAuthHandler):
| 354|    |-  def http_error_401(self, req, fp, code, msg, headers):
| 355|    |-    _AddPasswordFromUserInput(self, msg, req)
| 356|    |-    return urllib.request.HTTPDigestAuthHandler.http_error_401(
| 357|    |-      self, req, fp, code, msg, headers)
| 358|    |-
| 359|    |-  def http_error_auth_reqed(self, auth_header, host, req, headers):
| 360|    |-    try:
| 361|    |-      old_add_header = req.add_header
| 362|    |-      def _add_header(name, val):
| 363|    |-        val = val.replace('\n', '')
| 364|    |-        old_add_header(name, val)
| 365|    |-      req.add_header = _add_header
| 366|    |-      return urllib.request.AbstractDigestAuthHandler.http_error_auth_reqed(
| 367|    |-        self, auth_header, host, req, headers)
| 368|    |-    except:
| 369|    |-      reset = getattr(self, 'reset_retry_count', None)
| 370|    |-      if reset is not None:
| 371|    |-        reset()
| 372|    |-      elif getattr(self, 'retried', None):
| 373|    |-        self.retried = 0
| 374|    |-      raise
| 375|    |-
| 376|    |-class _KerberosAuthHandler(urllib.request.BaseHandler):
| 377|    |-  def __init__(self):
| 378|    |-    self.retried = 0
| 379|    |-    self.context = None
| 380|    |-    self.handler_order = urllib.request.BaseHandler.handler_order - 50
| 381|    |-
| 382|    |-  def http_error_401(self, req, fp, code, msg, headers): # pylint:disable=unused-argument
| 383|    |-    host = req.get_host()
| 384|    |-    retry = self.http_error_auth_reqed('www-authenticate', host, req, headers)
| 385|    |-    return retry
| 386|    |-
| 387|    |-  def http_error_auth_reqed(self, auth_header, host, req, headers):
| 388|    |-    try:
| 389|    |-      spn = "HTTP@%s" % host
| 390|    |-      authdata = self._negotiate_get_authdata(auth_header, headers)
| 391|    |-
| 392|    |-      if self.retried > 3:
| 393|    |-        raise urllib.request.HTTPError(req.get_full_url(), 401,
| 394|    |-          "Negotiate auth failed", headers, None)
| 395|    |-      else:
| 396|    |-        self.retried += 1
| 397|    |-
| 398|    |-      neghdr = self._negotiate_get_svctk(spn, authdata)
| 399|    |-      if neghdr is None:
| 400|    |-        return None
| 401|    |-
| 402|    |-      req.add_unredirected_header('Authorization', neghdr)
| 403|    |-      response = self.parent.open(req)
| 404|    |-
| 405|    |-      srvauth = self._negotiate_get_authdata(auth_header, response.info())
| 406|    |-      if self._validate_response(srvauth):
| 407|    |-        return response
| 408|    |-    except kerberos.GSSError:
| 409|    |-      return None
| 410|    |-    except:
| 411|    |-      self.reset_retry_count()
| 412|    |-      raise
| 413|    |-    finally:
| 414|    |-      self._clean_context()
| 415|    |-
| 416|    |-  def reset_retry_count(self):
| 417|    |-    self.retried = 0
| 418|    |-
| 419|    |-  def _negotiate_get_authdata(self, auth_header, headers):
| 420|    |-    authhdr = headers.get(auth_header, None)
| 421|    |-    if authhdr is not None:
| 422|    |-      for mech_tuple in authhdr.split(","):
| 423|    |-        mech, __, authdata = mech_tuple.strip().partition(" ")
| 424|    |-        if mech.lower() == "negotiate":
| 425|    |-          return authdata.strip()
| 426|    |-    return None
| 427|    |-
| 428|    |-  def _negotiate_get_svctk(self, spn, authdata):
| 429|    |-    if authdata is None:
| 430|    |-      return None
| 431|    |-
| 432|    |-    result, self.context = kerberos.authGSSClientInit(spn)
| 433|    |-    if result < kerberos.AUTH_GSS_COMPLETE:
| 434|    |-      return None
| 435|    |-
| 436|    |-    result = kerberos.authGSSClientStep(self.context, authdata)
| 437|    |-    if result < kerberos.AUTH_GSS_CONTINUE:
| 438|    |-      return None
| 439|    |-
| 440|    |-    response = kerberos.authGSSClientResponse(self.context)
| 441|    |-    return "Negotiate %s" % response
| 442|    |-
| 443|    |-  def _validate_response(self, authdata):
| 444|    |-    if authdata is None:
| 445|    |-      return None
| 446|    |-    result = kerberos.authGSSClientStep(self.context, authdata)
| 447|    |-    if result == kerberos.AUTH_GSS_COMPLETE:
| 448|    |-      return True
| 449|    |-    return None
| 450|    |-
| 451|    |-  def _clean_context(self):
| 452|    |-    if self.context is not None:
| 453|    |-      kerberos.authGSSClientClean(self.context)
| 454|    |-      self.context = None
| 455|    |-
| 456|    |-def init_http():
| 457|    |-  handlers = [_UserAgentHandler()]
| 458|    |-
| 459|    |-  mgr = urllib.request.HTTPPasswordMgrWithDefaultRealm()
| 460|    |-  try:
| 461|    |-    n = netrc.netrc()
| 462|    |-    for host in n.hosts:
| 463|    |-      p = n.hosts[host]
| 464|    |-      mgr.add_password(p[1], 'http://%s/'  % host, p[0], p[2])
| 465|    |-      mgr.add_password(p[1], 'https://%s/' % host, p[0], p[2])
| 466|    |-  except netrc.NetrcParseError:
| 467|    |-    pass
| 468|    |-  except IOError:
| 469|    |-    pass
| 470|    |-  handlers.append(_BasicAuthHandler(mgr))
| 471|    |-  handlers.append(_DigestAuthHandler(mgr))
| 472|    |-  if kerberos:
| 473|    |-    handlers.append(_KerberosAuthHandler())
| 474|    |-
| 475|    |-  if 'http_proxy' in os.environ:
| 476|    |-    url = os.environ['http_proxy']
| 477|    |-    handlers.append(urllib.request.ProxyHandler({'http': url, 'https': url}))
| 478|    |-  if 'REPO_CURL_VERBOSE' in os.environ:
| 479|    |-    handlers.append(urllib.request.HTTPHandler(debuglevel=1))
| 480|    |-    handlers.append(urllib.request.HTTPSHandler(debuglevel=1))
| 481|    |-  urllib.request.install_opener(urllib.request.build_opener(*handlers))
| 482|    |-
| 483|    |-def _Main(argv):
| 484|    |-  result = 0
| 485|    |-
| 486|    |-  opt = optparse.OptionParser(usage="repo wrapperinfo -- ...")
| 487|    |-  opt.add_option("--repo-dir", dest="repodir",
| 488|    |-                 help="path to .repo/")
| 489|    |-  opt.add_option("--wrapper-version", dest="wrapper_version",
| 490|    |-                 help="version of the wrapper script")
| 491|    |-  opt.add_option("--wrapper-path", dest="wrapper_path",
| 492|    |-                 help="location of the wrapper script")
| 493|    |-  _PruneOptions(argv, opt)
| 494|    |-  opt, argv = opt.parse_args(argv)
| 495|    |-
| 496|    |-  _CheckWrapperVersion(opt.wrapper_version, opt.wrapper_path)
| 497|    |-  _CheckRepoDir(opt.repodir)
| 498|    |-
| 499|    |-  Version.wrapper_version = opt.wrapper_version
| 500|    |-  Version.wrapper_path = opt.wrapper_path
| 501|    |-
| 502|    |-  repo = _Repo(opt.repodir)
| 503|    |-  try:
| 504|    |-    try:
| 505|    |-      init_ssh()
| 506|    |-      init_http()
| 507|    |-      result = repo._Run(argv) or 0
| 508|    |-    finally:
| 509|    |-      close_ssh()
| 510|    |-  except KeyboardInterrupt:
| 511|    |-    print('aborted by user', file=sys.stderr)
| 512|    |-    result = 1
| 513|    |-  except ManifestParseError as mpe:
| 514|    |-    print('fatal: %s' % mpe, file=sys.stderr)
| 515|    |-    result = 1
| 516|    |-  except RepoChangedException as rce:
| 517|    |-    # If repo changed, re-exec ourselves.
| 518|    |-    #
| 519|    |-    argv = list(sys.argv)
| 520|    |-    argv.extend(rce.extra_args)
| 521|    |-    try:
| 522|    |-      os.execv(__file__, argv)
| 523|    |-    except OSError as e:
| 524|    |-      print('fatal: cannot restart repo after upgrade', file=sys.stderr)
| 525|    |-      print('fatal: %s' % e, file=sys.stderr)
| 526|    |-      result = 128
| 527|    |-
| 528|    |-  sys.exit(result)
|    | 525|+        print('aborted by user', file=sys.stderr)
|    | 526|+        result = 1
|    | 527|+    except ManifestParseError as mpe:
|    | 528|+        print('fatal: %s' % mpe, file=sys.stderr)
|    | 529|+        result = 1
|    | 530|+    except RepoChangedException as rce:
|    | 531|+        # If repo changed, re-exec ourselves.
|    | 532|+        #
|    | 533|+        argv = list(sys.argv)
|    | 534|+        argv.extend(rce.extra_args)
|    | 535|+        try:
|    | 536|+            os.execv(__file__, argv)
|    | 537|+        except OSError as e:
|    | 538|+            print('fatal: cannot restart repo after upgrade', file=sys.stderr)
|    | 539|+            print('fatal: %s' % e, file=sys.stderr)
|    | 540|+            result = 128
|    | 541|+
|    | 542|+    sys.exit(result)
| 529| 543| 
| 530| 544| if __name__ == '__main__':
| 531| 545|   _Main(sys.argv[1:])
[INFO][02:00:47] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/main.py
|    |++++| /app/main.py
| 528| 528|   sys.exit(result)
| 529| 529| 
| 530| 530| if __name__ == '__main__':
| 531|    |-  _Main(sys.argv[1:])

[INFO]|    | 531|+    _Main(sys.argv[1:])
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/selfupdate.py
|    |++++| /app/subcmds/selfupdate.py
|  21|  21| from subcmds.sync import _PostRepoUpgrade
|  22|  22| from subcmds.sync import _PostRepoFetch
|  23|  23| 
|    |  24|+
|  24|  25| class Selfupdate(Command, MirrorSafeCommand):
|  25|    |-  common = False
|  26|    |-  helpSummary = "Update repo to the latest version"
|  27|    |-  helpUsage = """
|    |  26|+    common = False
|    |  27|+    helpSummary = "Update repo to the latest version"
|    |  28|+    helpUsage = """
|  28|  29| %prog
|  29|  30| """
[02:00:47] Applied 'ShowPatchAction' on 'main.py' from 'PEP8Bear'.
[INFO][02:00:47] Applied 'ShowPatchAction' on 'subcmds/selfupdate.py' from 'PEP8Bear'.
|  30|  31|   helpDescription = """
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/selfupdate.py
|    |++++| /app/subcmds/selfupdate.py
|  27|  27|   helpUsage = """
|  28|  28| %prog
|  29|  29| """
|  30|    |-  helpDescription = """
|    |  30|+    helpDescription = """
|  31|  31| The '%prog' command upgrades repo to the latest version, if a
|  32|  32| newer version is available.
[INFO][02:00:47] Applied 'ShowPatchAction' on 'subcmds/selfupdate.py' from 'PEP8Bear'.
|  33|  33| 
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/selfupdate.py
|    |++++| /app/subcmds/selfupdate.py
|  35|  35| need to be performed by an end-user.
|  36|  36| """
|  37|  37| 
|  38|    |-  def _Options(self, p):
|  39|    |-    g = p.add_option_group('repo Version options')
|  40|    |-    g.add_option('--no-repo-verify',
|  41|    |-                 dest='no_repo_verify', action='store_true',
|  42|    |-                 help='do not verify repo source code')
|  43|    |-    g.add_option('--repo-upgraded',
|  44|    |-                 dest='repo_upgraded', action='store_true',
|  45|    |-                 help=SUPPRESS_HELP)
|    |  38|+    def _Options(self, p):
|    |  39|+        g = p.add_option_group('repo Version options')
|    |  40|+        g.add_option('--no-repo-verify',
|    |  41|+                     dest='no_repo_verify', action='store_true',
|    |  42|+                     help='do not verify repo source code')
|    |  43|+        g.add_option('--repo-upgraded',
|    |  44|+                     dest='repo_upgraded', action='store_true',
|    |  45|+                     help=SUPPRESS_HELP)
|  46|  46| 
|  47|    |-  def Execute(self, opt, args):
|  48|    |-    rp = self.manifest.repoProject
|  49|    |-    rp.PreSync()
|    |  47|+    def Execute(self, opt, args):
|    |  48|+        rp = self.manifest.repoProject
|    |  49|+        rp.PreSync()
|  50|  50| 
|  51|    |-    if opt.repo_upgraded:
|  52|    |-      _PostRepoUpgrade(self.manifest)
|    |  51|+        if opt.repo_upgraded:
|    |  52|+            _PostRepoUpgrade(self.manifest)
|  53|  53| 
|  54|    |-    else:
|  55|    |-      if not rp.Sync_NetworkHalf():
|  56|    |-        print("error: can't update repo", file=sys.stderr)
|  57|    |-        sys.exit(1)
|    |  54|+        else:
|    |  55|+            if not rp.Sync_NetworkHalf():
|    |  56|+                print("error: can't update repo", file=sys.stderr)
|    |  57|+                sys.exit(1)
|  58|  58| 
|  59|    |-      rp.bare_git.gc('--auto')
|  60|    |-      _PostRepoFetch(rp,
|  61|    |-                     no_repo_verify = opt.no_repo_verify,
|  62|    |-                     verbose = True)
|    |  59|+            rp.bare_git.gc('--auto')
|    |  60|+            _PostRepoFetch(rp,
|    |  61|+                           no_repo_verify=opt.no_repo_verify,
|    |  62|+                           verbose=True)
[INFO][02:00:47] Applied 'ShowPatchAction' on 'subcmds/selfupdate.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/forall.py
|    |++++| /app/subcmds/forall.py
|  36|  36| 
|  37|  37| 
|  38|  38| class ForallColoring(Coloring):
|  39|    |-  def __init__(self, config):
|  40|    |-    Coloring.__init__(self, config, 'forall')
|  41|    |-    self.project = self.printer('project', attr='bold')
|    |  39|+
|    |  40|+    def __init__(self, config):
|    |  41|+        Coloring.__init__(self, config, 'forall')
|    |  42|+        self.project = self.printer('project', attr='bold')
|  42|  43| 
|  43|  44| 
|  44|  45| class Forall(Command, MirrorSafeCommand):
[INFO][02:00:47] Applied 'ShowPatchAction' on 'subcmds/forall.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/forall.py
|    |++++| /app/subcmds/forall.py
|  42|  42| 
|  43|  43| 
|  44|  44| class Forall(Command, MirrorSafeCommand):
|  45|    |-  common = False
|  46|    |-  helpSummary = "Run a shell command in each project"
|  47|    |-  helpUsage = """
|    |  45|+    common = False
|    |  46|+    helpSummary = "Run a shell command in each project"
|    |  47|+    helpUsage = """
|  48|  48| %prog [<project>...] -c <command> [<arg>...]
|  49|  49| %prog -r str1 [str2] ... -c <command> [<arg>...]"
|  50|  50| """

[INFO][02:00:47] Applied 'ShowPatchAction' on 'subcmds/forall.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/forall.py
|    |++++| /app/subcmds/forall.py
|  48|  48| %prog [<project>...] -c <command> [<arg>...]
|  49|  49| %prog -r str1 [str2] ... -c <command> [<arg>...]"
|  50|  50| """
|  51|    |-  helpDescription = """
|    |  51|+    helpDescription = """
|  52|  52| Executes the same shell command in each project.
|  53|  53| 
|  54|  54| The -r option allows running the command only on projects matching
[INFO][02:00:47] Applied 'ShowPatchAction' on 'subcmds/forall.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/forall.py
|    |++++| /app/subcmds/forall.py
| 112| 112| without iterating through the remaining projects.
| 113| 113| """
| 114| 114| 
| 115|    |-  def _Options(self, p):

| 116|    |-    def cmd(option, opt_str, value, parser):
| 117|    |-      setattr(parser.values, option.dest, list(parser.rargs))
| 118|    |-      while parser.rargs:
| 119|    |-        del parser.rargs[0]
| 120|    |-    p.add_option('-r', '--regex',
| 121|    |-                 dest='regex', action='store_true',
| 122|    |-                 help="Execute the command only on projects matching regex or wildcard expression")
| 123|    |-    p.add_option('-i', '--inverse-regex',
| 124|    |-                 dest='inverse_regex', action='store_true',
| 125|    |-                 help="Execute the command only on projects not matching regex or wildcard expression")
| 126|    |-    p.add_option('-g', '--groups',
| 127|    |-                 dest='groups',
| 128|    |-                 help="Execute the command only on projects matching the specified groups")
| 129|    |-    p.add_option('-c', '--command',
| 130|    |-                 help='Command (and arguments) to execute',
| 131|    |-                 dest='command',
| 132|    |-                 action='callback',
| 133|    |-                 callback=cmd)
| 134|    |-    p.add_option('-e', '--abort-on-errors',
| 135|    |-                 dest='abort_on_errors', action='store_true',
| 136|    |-                 help='Abort if a command exits unsuccessfully')
| 137|    |-
| 138|    |-    g = p.add_option_group('Output')
| 139|    |-    g.add_option('-p',
| 140|    |-                 dest='project_header', action='store_true',
| 141|    |-                 help='Show project headers before output')
| 142|    |-    g.add_option('-v', '--verbose',
| 143|    |-                 dest='verbose', action='store_true',
| 144|    |-                 help='Show command error messages')
| 145|    |-    g.add_option('-j', '--jobs',
| 146|    |-                 dest='jobs', action='store', type='int', default=1,
| 147|    |-                 help='number of commands to execute simultaneously')
| 148|    |-
| 149|    |-  def WantPager(self, opt):
| 150|    |-    return opt.project_header and opt.jobs == 1
| 151|    |-
| 152|    |-  def _SerializeProject(self, project):
| 153|    |-    """ Serialize a project._GitGetByExec instance.
| 154|    |-
| 155|    |-    project._GitGetByExec is not pickle-able. Instead of trying to pass it
| 156|    |-    around between processes, make a dict ourselves containing only the
| 157|    |-    attributes that we need.
|    | 115|+    def _Options(self, p):
|    | 116|+        def cmd(option, opt_str, value, parser):
|    | 117|+            setattr(parser.values, option.dest, list(parser.rargs))
|    | 118|+            while parser.rargs:
|    | 119|+                del parser.rargs[0]
|    | 120|+        p.add_option('-r', '--regex',
|    | 121|+                     dest='regex', action='store_true',
|    | 122|+                     help="Execute the command only on projects matching regex or wildcard expression")
|    | 123|+        p.add_option('-i', '--inverse-regex',
|    | 124|+                     dest='inverse_regex', action='store_true',
|    | 125|+                     help="Execute the command only on projects not matching regex or wildcard expression")
|    | 126|+        p.add_option('-g', '--groups',
|    | 127|+                     dest='groups',
|    | 128|+                     help="Execute the command only on projects matching the specified groups")
|    | 129|+        p.add_option('-c', '--command',
|    | 130|+                     help='Command (and arguments) to execute',
|    | 131|+                     dest='command',
|    | 132|+                     action='callback',
|    | 133|+                     callback=cmd)
|    | 134|+        p.add_option('-e', '--abort-on-errors',
|    | 135|+                     dest='abort_on_errors', action='store_true',
|    | 136|+                     help='Abort if a command exits unsuccessfully')
|    | 137|+
|    | 138|+        g = p.add_option_group('Output')
|    | 139|+        g.add_option('-p',
|    | 140|+                     dest='project_header', action='store_true',
|    | 141|+                     help='Show project headers before output')
|    | 142|+        g.add_option('-v', '--verbose',
|    | 143|+                     dest='verbose', action='store_true',
|    | 144|+                     help='Show command error messages')
|    | 145|+        g.add_option('-j', '--jobs',
|    | 146|+                     dest='jobs', action='store', type='int', default=1,
|    | 147|+                     help='number of commands to execute simultaneously')
|    | 148|+
|    | 149|+    def WantPager(self, opt):
|    | 150|+        return opt.project_header and opt.jobs == 1
|    | 151|+
|    | 152|+    def _SerializeProject(self, project):
|    | 153|+        """ Serialize a project._GitGetByExec instance.
|    | 154|+
|    | 155|+        project._GitGetByExec is not pickle-able. Instead of trying to pass it
|    | 156|+        around between processes, make a dict ourselves containing only the
|    | 157|+        attributes that we need.
|    | 158|+
|    | 159|+        """
|    | 160|+        if not self.manifest.IsMirror:
|    | 161|+            lrev = project.GetRevisionId()
|    | 162|+        else:
|    | 163|+            lrev = None
|    | 164|+        return {
|    | 165|+          'name': project.name,
|    | 166|+          'relpath': project.relpath,
|    | 167|+          'remote_name': project.remote.name,
|    | 168|+          'lrev': lrev,
|    | 169|+          'rrev': project.revisionExpr,
|    | 170|+          'annotations': dict((a.name, a.value) for a in project.annotations),
|    | 171|+          'gitdir': project.gitdir,
|    | 172|+          'worktree': project.worktree,
|    | 173|+        }
|    | 174|+
|    | 175|+    def Execute(self, opt, args):
|    | 176|+        if not opt.command:
|    | 177|+            self.Usage()
|    | 178|+
|    | 179|+        cmd = [opt.command[0]]
|    | 180|+
|    | 181|+        shell = True
|    | 182|+        if re.compile(r'^[a-z0-9A-Z_/\.-]+$').match(cmd[0]):
|    | 183|+            shell = False
|    | 184|+
|    | 185|+        if shell:
|    | 186|+            cmd.append(cmd[0])
|    | 187|+        cmd.extend(opt.command[1:])
|    | 188|+
|    | 189|+        if  opt.project_header \
|    | 190|+                and not shell \
|    | 191|+                and cmd[0] == 'git':
|    | 192|+            # If this is a direct git command that can enable colorized
|    | 193|+            # output and the user prefers coloring, add --color into the
|    | 194|+            # command line because we are going to wrap the command into
|    | 195|+            # a pipe and git won't know coloring should activate.
|    | 196|+            #
|    | 197|+            for cn in cmd[1:]:
|    | 198|+                if not cn.startswith('-'):
|    | 199|+                    break
|    | 200|+            else:
|    | 201|+                cn = None
|    | 202|+            # pylint: disable=W0631
|    | 203|+            if cn and cn in _CAN_COLOR:
|    | 204|+                class ColorCmd(Coloring):
|    | 205|+
|    | 206|+                    def __init__(self, config, cmd):
|    | 207|+                        Coloring.__init__(self, config, cmd)
|    | 208|+                if ColorCmd(self.manifest.manifestProject.config, cn).is_on:
|    | 209|+                    cmd.insert(cmd.index(cn) + 1, '--color')
|    | 210|+            # pylint: enable=W0631
|    | 211|+
|    | 212|+        mirror = self.manifest.IsMirror
|    | 213|+        rc = 0
|    | 214|+
|    | 215|+        smart_sync_manifest_name = "smart_sync_override.xml"
|    | 216|+        smart_sync_manifest_path = os.path.join(
|    | 217|+          self.manifest.manifestProject.worktree, smart_sync_manifest_name)
|    | 218|+
|    | 219|+        if os.path.isfile(smart_sync_manifest_path):
|    | 220|+            self.manifest.Override(smart_sync_manifest_path)
|    | 221|+
|    | 222|+        if opt.regex:
|    | 223|+            projects = self.FindProjects(args)
|    | 224|+        elif opt.inverse_regex:
|    | 225|+            projects = self.FindProjects(args, inverse=True)
|    | 226|+        else:
|    | 227|+            projects = self.GetProjects(args, groups=opt.groups)
|    | 228|+
|    | 229|+        os.environ['REPO_COUNT'] = str(len(projects))
|    | 230|+
|    | 231|+        pool = multiprocessing.Pool(opt.jobs, InitWorker)
|    | 232|+        try:
|    | 233|+            config = self.manifest.manifestProject.config
|    | 234|+            results_it = pool.imap(
|    | 235|+               DoWorkWrapper,
|    | 236|+               self.ProjectArgs(projects, mirror, opt, cmd, shell, config))
|    | 237|+            pool.close()
|    | 238|+            for r in results_it:
|    | 239|+                rc = rc or r
|    | 240|+                if r != 0 and opt.abort_on_errors:
|    | 241|+                    raise Exception('Aborting due to previous error')
|    | 242|+        except (KeyboardInterrupt, WorkerKeyboardInterrupt):
|    | 243|+            # Catch KeyboardInterrupt raised inside and outside of workers
|    | 244|+            print('Interrupted - terminating the pool')
|    | 245|+            pool.terminate()
|    | 246|+            rc = rc or errno.EINTR
|    | 247|+        except Exception as e:
|    | 248|+            # Catch any other exceptions raised
|    | 249|+            print('Got an error, terminating the pool: %s: %s' %
|    | 250|+                  (type(e).__name__, e),
|    | 251|+                  file=sys.stderr)
|    | 252|+            pool.terminate()
|    | 253|+            rc = rc or getattr(e, 'errno', 1)
|    | 254|+        finally:
|    | 255|+            pool.join()
|    | 256|+        if rc != 0:
|    | 257|+            sys.exit(rc)
|    | 258|+
|    | 259|+    def ProjectArgs(self, projects, mirror, opt, cmd, shell, config):
|    | 260|+        for cnt, p in enumerate(projects):
|    | 261|+            try:
|    | 262|+                project = self._SerializeProject(p)
|    | 263|+            except Exception as e:
|    | 264|+                print('Project list error on project %s: %s: %s' %
|    | 265|+                      (p.name, type(e).__name__, e),
|    | 266|+                      file=sys.stderr)
|    | 267|+                return
|    | 268|+            except KeyboardInterrupt:
|    | 269|+                print('Project list interrupted',
|    | 270|+                      file=sys.stderr)
|    | 271|+                return
|    | 272|+            yield [mirror, opt, cmd, shell, cnt, config, project]
|    | 273|+
|    | 274|+
|    | 275|+class WorkerKeyboardInterrupt(Exception):
|    | 276|+    """ Keyboard interrupt exception for worker processes. """
|    | 277|+    pass
|    | 278|+
|    | 279|+
|    | 280|+def InitWorker():
|    | 281|+    signal.signal(signal.SIGINT, signal.SIG_IGN)
|    | 282|+
|    | 283|+
|    | 284|+def DoWorkWrapper(args):
|    | 285|+    """ A wrapper around the DoWork() method.
|    | 286|+
|    | 287|+    Catch the KeyboardInterrupt exceptions here and re-raise them as a different,
|    | 288|+    ``Exception``-based exception to stop it flooding the console with stacktraces
|    | 289|+    and making the parent hang indefinitely.
| 158| 290| 
| 159| 291|     """
| 160| 292|     if not self.manifest.IsMirror:
[INFO][02:00:47] Applied 'ShowPatchAction' on 'subcmds/forall.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/forall.py
|    |++++| /app/subcmds/forall.py
| 157| 157|     attributes that we need.
| 158| 158| 
| 159| 159|     """
| 160|    |-    if not self.manifest.IsMirror:
| 161|    |-      lrev = project.GetRevisionId()
|    | 160|+    project = args.pop()
|    | 161|+    try:
|    | 162|+        return DoWork(project, *args)
|    | 163|+    except KeyboardInterrupt:
|    | 164|+        print('%s: Worker interrupted' % project['name'])
|    | 165|+        raise WorkerKeyboardInterrupt()
|    | 166|+
|    | 167|+
|    | 168|+def DoWork(project, mirror, opt, cmd, shell, cnt, config):
|    | 169|+    env = os.environ.copy()
|    | 170|+
|    | 171|+    def setenv(name, val):
|    | 172|+        if val is None:
|    | 173|+            val = ''
|    | 174|+        if hasattr(val, 'encode'):
|    | 175|+            val = val.encode()
|    | 176|+        env[name] = val
|    | 177|+
|    | 178|+    setenv('REPO_PROJECT', project['name'])
|    | 179|+    setenv('REPO_PATH', project['relpath'])
|    | 180|+    setenv('REPO_REMOTE', project['remote_name'])
|    | 181|+    setenv('REPO_LREV', project['lrev'])
|    | 182|+    setenv('REPO_RREV', project['rrev'])
|    | 183|+    setenv('REPO_I', str(cnt + 1))
|    | 184|+    for name in project['annotations']:
|    | 185|+        setenv("REPO__%s" % (name), project['annotations'][name])
|    | 186|+
|    | 187|+    if mirror:
|    | 188|+        setenv('GIT_DIR', project['gitdir'])
|    | 189|+        cwd = project['gitdir']
| 162| 190|     else:
| 163|    |-      lrev = None
| 164|    |-    return {
| 165|    |-      'name': project.name,
| 166|    |-      'relpath': project.relpath,
| 167|    |-      'remote_name': project.remote.name,
| 168|    |-      'lrev': lrev,
| 169|    |-      'rrev': project.revisionExpr,
| 170|    |-      'annotations': dict((a.name, a.value) for a in project.annotations),
| 171|    |-      'gitdir': project.gitdir,
| 172|    |-      'worktree': project.worktree,
| 173|    |-    }
| 174|    |-
| 175|    |-  def Execute(self, opt, args):
| 176|    |-    if not opt.command:
| 177|    |-      self.Usage()
| 178|    |-
| 179|    |-    cmd = [opt.command[0]]
| 180|    |-
| 181|    |-    shell = True
| 182|    |-    if re.compile(r'^[a-z0-9A-Z_/\.-]+$').match(cmd[0]):
| 183|    |-      shell = False
| 184|    |-
| 185|    |-    if shell:
| 186|    |-      cmd.append(cmd[0])
| 187|    |-    cmd.extend(opt.command[1:])
| 188|    |-
| 189|    |-    if  opt.project_header \
| 190|    |-    and not shell \
| 191|    |-    and cmd[0] == 'git':
| 192|    |-      # If this is a direct git command that can enable colorized
| 193|    |-      # output and the user prefers coloring, add --color into the
| 194|    |-      # command line because we are going to wrap the command into
| 195|    |-      # a pipe and git won't know coloring should activate.
| 196|    |-      #
| 197|    |-      for cn in cmd[1:]:
| 198|    |-        if not cn.startswith('-'):
| 199|    |-          break
| 200|    |-      else:
| 201|    |-        cn = None
| 202|    |-      # pylint: disable=W0631
| 203|    |-      if cn and cn in _CAN_COLOR:
| 204|    |-        class ColorCmd(Coloring):
| 205|    |-          def __init__(self, config, cmd):
| 206|    |-            Coloring.__init__(self, config, cmd)
| 207|    |-        if ColorCmd(self.manifest.manifestProject.config, cn).is_on:
| 208|    |-          cmd.insert(cmd.index(cn) + 1, '--color')
| 209|    |-      # pylint: enable=W0631
| 210|    |-
| 211|    |-    mirror = self.manifest.IsMirror
| 212|    |-    rc = 0
| 213|    |-
| 214|    |-    smart_sync_manifest_name = "smart_sync_override.xml"
| 215|    |-    smart_sync_manifest_path = os.path.join(
| 216|    |-      self.manifest.manifestProject.worktree, smart_sync_manifest_name)
| 217|    |-
| 218|    |-    if os.path.isfile(smart_sync_manifest_path):
| 219|    |-      self.manifest.Override(smart_sync_manifest_path)
| 220|    |-
| 221|    |-    if opt.regex:
| 222|    |-      projects = self.FindProjects(args)
| 223|    |-    elif opt.inverse_regex:
| 224|    |-      projects = self.FindProjects(args, inverse=True)
|    | 191|+        cwd = project['worktree']
|    | 192|+
|    | 193|+    if not os.path.exists(cwd):
|    | 194|+        if (opt.project_header and opt.verbose) \
|    | 195|+                or not opt.project_header:
|    | 196|+            print('skipping %s/' % project['relpath'], file=sys.stderr)
|    | 197|+        return
|    | 198|+
|    | 199|+    if opt.project_header:
|    | 200|+        stdin = subprocess.PIPE
|    | 201|+        stdout = subprocess.PIPE
|    | 202|+        stderr = subprocess.PIPE
| 225| 203|     else:
| 226|    |-      projects = self.GetProjects(args, groups=opt.groups)
| 227|    |-
| 228|    |-    os.environ['REPO_COUNT'] = str(len(projects))
| 229|    |-
| 230|    |-    pool = multiprocessing.Pool(opt.jobs, InitWorker)
| 231|    |-    try:
| 232|    |-      config = self.manifest.manifestProject.config
| 233|    |-      results_it = pool.imap(
| 234|    |-         DoWorkWrapper,
| 235|    |-         self.ProjectArgs(projects, mirror, opt, cmd, shell, config))
| 236|    |-      pool.close()
| 237|    |-      for r in results_it:
| 238|    |-        rc = rc or r
| 239|    |-        if r != 0 and opt.abort_on_errors:
| 240|    |-          raise Exception('Aborting due to previous error')
| 241|    |-    except (KeyboardInterrupt, WorkerKeyboardInterrupt):
| 242|    |-      # Catch KeyboardInterrupt raised inside and outside of workers
| 243|    |-      print('Interrupted - terminating the pool')
| 244|    |-      pool.terminate()
| 245|    |-      rc = rc or errno.EINTR
| 246|    |-    except Exception as e:
| 247|    |-      # Catch any other exceptions raised
| 248|    |-      print('Got an error, terminating the pool: %s: %s' %
| 249|    |-              (type(e).__name__, e),
| 250|    |-            file=sys.stderr)
| 251|    |-      pool.terminate()
| 252|    |-      rc = rc or getattr(e, 'errno', 1)
| 253|    |-    finally:
| 254|    |-      pool.join()
| 255|    |-    if rc != 0:
| 256|    |-      sys.exit(rc)
| 257|    |-
| 258|    |-  def ProjectArgs(self, projects, mirror, opt, cmd, shell, config):
| 259|    |-    for cnt, p in enumerate(projects):
| 260|    |-      try:
| 261|    |-        project = self._SerializeProject(p)
| 262|    |-      except Exception as e:
| 263|    |-        print('Project list error on project %s: %s: %s' %
| 264|    |-                (p.name, type(e).__name__, e),
| 265|    |-              file=sys.stderr)
| 266|    |-        return
| 267|    |-      except KeyboardInterrupt:
| 268|    |-        print('Project list interrupted',
| 269|    |-              file=sys.stderr)
| 270|    |-        return
| 271|    |-      yield [mirror, opt, cmd, shell, cnt, config, project]
| 272|    |-
| 273|    |-class WorkerKeyboardInterrupt(Exception):
| 274|    |-  """ Keyboard interrupt exception for worker processes. """
| 275|    |-  pass
| 276|    |-
| 277|    |-
| 278|    |-def InitWorker():
| 279|    |-  signal.signal(signal.SIGINT, signal.SIG_IGN)
| 280|    |-
| 281|    |-def DoWorkWrapper(args):
| 282|    |-  """ A wrapper around the DoWork() method.
| 283|    |-
| 284|    |-  Catch the KeyboardInterrupt exceptions here and re-raise them as a different,
| 285|    |-  ``Exception``-based exception to stop it flooding the console with stacktraces
| 286|    |-  and making the parent hang indefinitely.
| 287|    |-
| 288|    |-  """
| 289|    |-  project = args.pop()
| 290|    |-  try:
| 291|    |-    return DoWork(project, *args)
| 292|    |-  except KeyboardInterrupt:
| 293|    |-    print('%s: Worker interrupted' % project['name'])
| 294|    |-    raise WorkerKeyboardInterrupt()
| 295|    |-
| 296|    |-
| 297|    |-def DoWork(project, mirror, opt, cmd, shell, cnt, config):
| 298|    |-  env = os.environ.copy()
| 299|    |-  def setenv(name, val):
| 300|    |-    if val is None:
| 301|    |-      val = ''
| 302|    |-    if hasattr(val, 'encode'):
| 303|    |-      val = val.encode()
| 304|    |-    env[name] = val
| 305|    |-
| 306|    |-  setenv('REPO_PROJECT', project['name'])
| 307|    |-  setenv('REPO_PATH', project['relpath'])
| 308|    |-  setenv('REPO_REMOTE', project['remote_name'])
| 309|    |-  setenv('REPO_LREV', project['lrev'])
| 310|    |-  setenv('REPO_RREV', project['rrev'])
| 311|    |-  setenv('REPO_I', str(cnt + 1))
| 312|    |-  for name in project['annotations']:
| 313|    |-    setenv("REPO__%s" % (name), project['annotations'][name])
| 314|    |-
| 315|    |-  if mirror:
| 316|    |-    setenv('GIT_DIR', project['gitdir'])
| 317|    |-    cwd = project['gitdir']
| 318|    |-  else:
| 319|    |-    cwd = project['worktree']
| 320|    |-
| 321|    |-  if not os.path.exists(cwd):
| 322|    |-    if (opt.project_header and opt.verbose) \
| 323|    |-    or not opt.project_header:
| 324|    |-      print('skipping %s/' % project['relpath'], file=sys.stderr)
| 325|    |-    return
| 326|    |-
| 327|    |-  if opt.project_header:
| 328|    |-    stdin = subprocess.PIPE
| 329|    |-    stdout = subprocess.PIPE
| 330|    |-    stderr = subprocess.PIPE
| 331|    |-  else:
| 332|    |-    stdin = None
| 333|    |-    stdout = None
| 334|    |-    stderr = None
| 335|    |-
| 336|    |-  p = subprocess.Popen(cmd,
| 337|    |-                       cwd=cwd,
| 338|    |-                       shell=shell,
| 339|    |-                       env=env,
| 340|    |-                       stdin=stdin,
| 341|    |-                       stdout=stdout,
| 342|    |-                       stderr=stderr)
| 343|    |-
| 344|    |-  if opt.project_header:
| 345|    |-    out = ForallColoring(config)
| 346|    |-    out.redirect(sys.stdout)
| 347|    |-    class sfd(object):
| 348|    |-      def __init__(self, fd, dest):
| 349|    |-        self.fd = fd
| 350|    |-        self.dest = dest
| 351|    |-      def fileno(self):
| 352|    |-        return self.fd.fileno()
| 353|    |-
| 354|    |-    empty = True
| 355|    |-    errbuf = ''
| 356|    |-
| 357|    |-    p.stdin.close()
| 358|    |-    s_in = [sfd(p.stdout, sys.stdout),
| 359|    |-            sfd(p.stderr, sys.stderr)]
| 360|    |-
| 361|    |-    for s in s_in:
| 362|    |-      flags = fcntl.fcntl(s.fd, fcntl.F_GETFL)
| 363|    |-      fcntl.fcntl(s.fd, fcntl.F_SETFL, flags | os.O_NONBLOCK)
| 364|    |-
| 365|    |-    while s_in:
| 366|    |-      in_ready, _out_ready, _err_ready = select.select(s_in, [], [])
| 367|    |-      for s in in_ready:
| 368|    |-        buf = s.fd.read(4096)
| 369|    |-        if not buf:
| 370|    |-          s.fd.close()
| 371|    |-          s_in.remove(s)
| 372|    |-          continue
| 373|    |-
| 374|    |-        if not opt.verbose:
| 375|    |-          if s.fd != p.stdout:
| 376|    |-            errbuf += buf
| 377|    |-            continue
| 378|    |-
| 379|    |-        if empty and out:
| 380|    |-          if not cnt == 0:
| 381|    |-            out.nl()
| 382|    |-
| 383|    |-          if mirror:
| 384|    |-            project_header_path = project['name']
| 385|    |-          else:
| 386|    |-            project_header_path = project['relpath']
| 387|    |-          out.project('project %s/', project_header_path)
| 388|    |-          out.nl()
| 389|    |-          out.flush()
| 390|    |-          if errbuf:
| 391|    |-            sys.stderr.write(errbuf)
| 392|    |-            sys.stderr.flush()
| 393|    |-            errbuf = ''
| 394|    |-          empty = False
| 395|    |-
| 396|    |-        s.dest.write(buf)
| 397|    |-        s.dest.flush()
| 398|    |-
| 399|    |-  r = p.wait()
| 400|    |-  return r
|    | 204|+        stdin = None
|    | 205|+        stdout = None
|    | 206|+        stderr = None
|    | 207|+
|    | 208|+    p = subprocess.Popen(cmd,
|    | 209|+                         cwd=cwd,
|    | 210|+                         shell=shell,
|    | 211|+                         env=env,
|    | 212|+                         stdin=stdin,
|    | 213|+                         stdout=stdout,
|    | 214|+                         stderr=stderr)
|    | 215|+
|    | 216|+    if opt.project_header:
|    | 217|+        out = ForallColoring(config)
|    | 218|+        out.redirect(sys.stdout)
|    | 219|+
|    | 220|+        class sfd(object):
|    | 221|+
|    | 222|+            def __init__(self, fd, dest):
|    | 223|+                self.fd = fd
|    | 224|+                self.dest = dest
|    | 225|+
|    | 226|+            def fileno(self):
|    | 227|+                return self.fd.fileno()
|    | 228|+
|    | 229|+        empty = True
|    | 230|+        errbuf = ''
|    | 231|+
|    | 232|+        p.stdin.close()
|    | 233|+        s_in = [sfd(p.stdout, sys.stdout),
|    | 234|+                sfd(p.stderr, sys.stderr)]
|    | 235|+
|    | 236|+        for s in s_in:
|    | 237|+            flags = fcntl.fcntl(s.fd, fcntl.F_GETFL)
|    | 238|+            fcntl.fcntl(s.fd, fcntl.F_SETFL, flags | os.O_NONBLOCK)
|    | 239|+
|    | 240|+        while s_in:
|    | 241|+            in_ready, _out_ready, _err_ready = select.select(s_in, [], [])
|    | 242|+            for s in in_ready:
|    | 243|+                buf = s.fd.read(4096)
|    | 244|+                if not buf:
|    | 245|+                    s.fd.close()
|    | 246|+                    s_in.remove(s)
|    | 247|+                    continue
|    | 248|+
|    | 249|+                if not opt.verbose:
|    | 250|+                    if s.fd != p.stdout:
|    | 251|+                        errbuf += buf
|    | 252|+                        continue
|    | 253|+
|    | 254|+                if empty and out:
|    | 255|+                    if not cnt == 0:
|    | 256|+                        out.nl()
|    | 257|+
|    | 258|+                    if mirror:
|    | 259|+                        project_header_path = project['name']
|    | 260|+                    else:
|    | 261|+                        project_header_path = project['relpath']
|    | 262|+                    out.project('project %s/', project_header_path)
|    | 263|+                    out.nl()
|    | 264|+                    out.flush()
|    | 265|+                    if errbuf:
|    | 266|+                        sys.stderr.write(errbuf)
|    | 267|+                        sys.stderr.flush()
|    | 268|+                        errbuf = ''
|    | 269|+                    empty = False
|    | 270|+
|    | 271|+                s.dest.write(buf)
|    | 272|+                s.dest.flush()
|    | 273|+
|    | 274|+    r = p.wait()
|    | 275|+    return r
[INFO][02:00:47] Applied 'ShowPatchAction' on 'subcmds/forall.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/cherry_pick.py
|    |++++| /app/subcmds/cherry_pick.py
|  21|  21| 
|  22|  22| CHANGE_ID_RE = re.compile(r'^\s*Change-Id: I([0-9a-f]{40})\s*$')
|  23|  23| 
|    |  24|+
|  24|  25| class CherryPick(Command):
|  25|    |-  common = True
|  26|    |-  helpSummary = "Cherry-pick a change."
|  27|    |-  helpUsage = """
|    |  26|+    common = True
|    |  27|+    helpSummary = "Cherry-pick a change."
|    |  28|+    helpUsage = """
|  28|  29| %prog <sha1>
|  29|  30| """
|  30|  31|   helpDescription = """
[INFO][02:00:47] Applied 'ShowPatchAction' on 'subcmds/cherry_pick.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/cherry_pick.py
|    |++++| /app/subcmds/cherry_pick.py
|  27|  27|   helpUsage = """
|  28|  28| %prog <sha1>
|  29|  29| """
|  30|    |-  helpDescription = """
|    |  30|+    helpDescription = """
|  31|  31| '%prog' cherry-picks a change from one branch to another.
|  32|  32| The change id will be updated, and a reference to the old
|  33|  33| change id will be added.
[INFO][02:00:47] Applied 'ShowPatchAction' on 'subcmds/cherry_pick.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/cherry_pick.py
|    |++++| /app/subcmds/cherry_pick.py
|  33|  33| change id will be added.
|  34|  34| """
|  35|  35| 
|  36|    |-  def _Options(self, p):
|  37|    |-    pass
|    |  36|+    def _Options(self, p):
|    |  37|+        pass
|  38|  38| 
|  39|    |-  def Execute(self, opt, args):
|  40|    |-    if len(args) != 1:
|  41|    |-      self.Usage()
|    |  39|+    def Execute(self, opt, args):
|    |  40|+        if len(args) != 1:
|    |  41|+            self.Usage()
|  42|  42| 
|  43|    |-    reference = args[0]
|    |  43|+        reference = args[0]
|  44|  44| 
|  45|    |-    p = GitCommand(None,
|  46|    |-                   ['rev-parse', '--verify', reference],
|  47|    |-                   capture_stdout = True,
|  48|    |-                   capture_stderr = True)
|  49|    |-    if p.Wait() != 0:
|  50|    |-      print(p.stderr, file=sys.stderr)
|  51|    |-      sys.exit(1)
|  52|    |-    sha1 = p.stdout.strip()
|    |  45|+        p = GitCommand(None,
|    |  46|+                       ['rev-parse', '--verify', reference],
|    |  47|+                       capture_stdout=True,
|    |  48|+                       capture_stderr=True)
|    |  49|+        if p.Wait() != 0:
|    |  50|+            print(p.stderr, file=sys.stderr)
|    |  51|+            sys.exit(1)
|    |  52|+        sha1 = p.stdout.strip()
|  53|  53| 
|  54|    |-    p = GitCommand(None, ['cat-file', 'commit', sha1], capture_stdout=True)
|  55|    |-    if p.Wait() != 0:
|  56|    |-      print("error: Failed to retrieve old commit message", file=sys.stderr)
|  57|    |-      sys.exit(1)
|  58|    |-    old_msg = self._StripHeader(p.stdout)
|    |  54|+        p = GitCommand(None, ['cat-file', 'commit', sha1], capture_stdout=True)
|    |  55|+        if p.Wait() != 0:
|    |  56|+            print("error: Failed to retrieve old commit message", file=sys.stderr)
|    |  57|+            sys.exit(1)
|    |  58|+        old_msg = self._StripHeader(p.stdout)
|  59|  59| 
|  60|    |-    p = GitCommand(None,
|  61|    |-                   ['cherry-pick', sha1],
|  62|    |-                   capture_stdout = True,
|  63|    |-                   capture_stderr = True)
|  64|    |-    status = p.Wait()
|    |  60|+        p = GitCommand(None,
|    |  61|+                       ['cherry-pick', sha1],
|    |  62|+                       capture_stdout=True,
|    |  63|+                       capture_stderr=True)
|    |  64|+        status = p.Wait()
|  65|  65| 
|  66|    |-    print(p.stdout, file=sys.stdout)
|  67|    |-    print(p.stderr, file=sys.stderr)
|    |  66|+        print(p.stdout, file=sys.stdout)
|    |  67|+        print(p.stderr, file=sys.stderr)
|  68|  68| 
|  69|    |-    if status == 0:
|  70|    |-      # The cherry-pick was applied correctly. We just need to edit the
|  71|    |-      # commit message.
|  72|    |-      new_msg = self._Reformat(old_msg, sha1)
|    |  69|+        if status == 0:
|    |  70|+            # The cherry-pick was applied correctly. We just need to edit the
|    |  71|+            # commit message.
|    |  72|+            new_msg = self._Reformat(old_msg, sha1)
|  73|  73| 
|  74|    |-      p = GitCommand(None, ['commit', '--amend', '-F', '-'],
|  75|    |-                     provide_stdin = True,
|  76|    |-                     capture_stdout = True,
|  77|    |-                     capture_stderr = True)
|  78|    |-      p.stdin.write(new_msg)
|  79|    |-      p.stdin.close()
|  80|    |-      if p.Wait() != 0:
|  81|    |-        print("error: Failed to update commit message", file=sys.stderr)
|  82|    |-        sys.exit(1)
|    |  74|+            p = GitCommand(None, ['commit', '--amend', '-F', '-'],
|    |  75|+                           provide_stdin=True,
|    |  76|+                           capture_stdout=True,
|    |  77|+                           capture_stderr=True)
|    |  78|+            p.stdin.write(new_msg)
|    |  79|+            p.stdin.close()
|    |  80|+            if p.Wait() != 0:
|    |  81|+                print("error: Failed to update commit message", file=sys.stderr)
|    |  82|+                sys.exit(1)
|  83|  83| 
|  84|    |-    else:
|  85|    |-      print('NOTE: When committing (please see above) and editing the commit '
|  86|    |-            'message, please remove the old Change-Id-line and add:')
|  87|    |-      print(self._GetReference(sha1), file=sys.stderr)
|  88|    |-      print(file=sys.stderr)
|    |  84|+        else:
|    |  85|+            print('NOTE: When committing (please see above) and editing the commit '
|    |  86|+                  'message, please remove the old Change-Id-line and add:')
|    |  87|+            print(self._GetReference(sha1), file=sys.stderr)
|    |  88|+            print(file=sys.stderr)
|  89|  89| 
|  90|    |-  def _IsChangeId(self, line):
|  91|    |-    return CHANGE_ID_RE.match(line)
|    |  90|+    def _IsChangeId(self, line):
|    |  91|+        return CHANGE_ID_RE.match(line)
|  92|  92| 
|  93|    |-  def _GetReference(self, sha1):
|  94|    |-    return "(cherry picked from commit %s)" % sha1
|    |  93|+    def _GetReference(self, sha1):
|    |  94|+        return "(cherry picked from commit %s)" % sha1
|  95|  95| 
|  96|    |-  def _StripHeader(self, commit_msg):
|  97|    |-    lines = commit_msg.splitlines()
|  98|    |-    return "\n".join(lines[lines.index("")+1:])
|    |  96|+    def _StripHeader(self, commit_msg):
|    |  97|+        lines = commit_msg.splitlines()
|    |  98|+        return "\n".join(lines[lines.index("")+1:])
|  99|  99| 
| 100|    |-  def _Reformat(self, old_msg, sha1):
| 101|    |-    new_msg = []
|    | 100|+    def _Reformat(self, old_msg, sha1):
|    | 101|+        new_msg = []
| 102| 102| 
| 103|    |-    for line in old_msg.splitlines():
| 104|    |-      if not self._IsChangeId(line):
| 105|    |-        new_msg.append(line)
|    | 103|+        for line in old_msg.splitlines():
|    | 104|+            if not self._IsChangeId(line):
|    | 105|+                new_msg.append(line)
| 106| 106| 
| 107|    |-    # Add a blank line between the message and the change id/reference
| 108|    |-    try:
| 109|    |-      if new_msg[-1].strip() != "":
| 110|    |-        new_msg.append("")
| 111|    |-    except IndexError:
| 112|    |-      pass
|    | 107|+        # Add a blank line between the message and the change id/reference
|    | 108|+        try:
|    | 109|+            if new_msg[-1].strip() != "":
|    | 110|+                new_msg.append("")
|    | 111|+        except IndexError:
|    | 112|+            pass
| 113| 113| 
| 114|    |-    new_msg.append(self._GetReference(sha1))
| 115|    |-    return "\n".join(new_msg)
|    | 114|+        new_msg.append(self._GetReference(sha1))
|    | 115|+        return "\n".join(new_msg)
[INFO][02:00:47] Applied 'ShowPatchAction' on 'subcmds/cherry_pick.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/list.py
|    |++++| /app/subcmds/list.py
|  18|  18| 
|  19|  19| from command import Command, MirrorSafeCommand
|  20|  20| 
|    |  21|+
|  21|  22| class List(Command, MirrorSafeCommand):
|  22|    |-  common = True
|  23|    |-  helpSummary = "List projects and their associated directories"
|  24|    |-  helpUsage = """
|    |  23|+    common = True
|    |  24|+    helpSummary = "List projects and their associated directories"
|    |  25|+    helpUsage = """
|  25|  26| %prog [-f] [<project>...]
|  26|  27| %prog [-f] -r str1 [str2]..."
|  27|  28| """
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/list.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/list.py
|    |++++| /app/subcmds/list.py
|  25|  25| %prog [-f] [<project>...]
|  26|  26| %prog [-f] -r str1 [str2]..."
|  27|  27| """
|  28|    |-  helpDescription = """
|    |  28|+    helpDescription = """
|  29|  29| List all projects; pass '.' to list the project for the cwd.
|  30|  30| 
|  31|  31| This is similar to running: repo forall -c 'echo "$REPO_PATH : $REPO_PROJECT"'.
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/list.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/list.py
|    |++++| /app/subcmds/list.py
|  31|  31| This is similar to running: repo forall -c 'echo "$REPO_PATH : $REPO_PROJECT"'.
|  32|  32| """
|  33|  33| 
|  34|    |-  def _Options(self, p):
|  35|    |-    p.add_option('-r', '--regex',
|  36|    |-                 dest='regex', action='store_true',
|  37|    |-                 help="Filter the project list based on regex or wildcard matching of strings")
|  38|    |-    p.add_option('-g', '--groups',
|  39|    |-                 dest='groups',
|  40|    |-                 help="Filter the project list based on the groups the project is in")
|  41|    |-    p.add_option('-f', '--fullpath',
|  42|    |-                 dest='fullpath', action='store_true',
|  43|    |-                 help="Display the full work tree path instead of the relative path")
|  44|    |-    p.add_option('-n', '--name-only',
|  45|    |-                 dest='name_only', action='store_true',
|  46|    |-                 help="Display only the name of the repository")
|  47|    |-    p.add_option('-p', '--path-only',
|  48|    |-                 dest='path_only', action='store_true',
|  49|    |-                 help="Display only the path of the repository")
|    |  34|+    def _Options(self, p):
|    |  35|+        p.add_option('-r', '--regex',
|    |  36|+                     dest='regex', action='store_true',
|    |  37|+                     help="Filter the project list based on regex or wildcard matching of strings")
|    |  38|+        p.add_option('-g', '--groups',
|    |  39|+                     dest='groups',
|    |  40|+                     help="Filter the project list based on the groups the project is in")
|    |  41|+        p.add_option('-f', '--fullpath',
|    |  42|+                     dest='fullpath', action='store_true',
|    |  43|+                     help="Display the full work tree path instead of the relative path")
|    |  44|+        p.add_option('-n', '--name-only',
|    |  45|+                     dest='name_only', action='store_true',
|    |  46|+                     help="Display only the name of the repository")
|    |  47|+        p.add_option('-p', '--path-only',
|    |  48|+                     dest='path_only', action='store_true',
|    |  49|+                     help="Display only the path of the repository")
|  50|  50| 
|  51|    |-  def Execute(self, opt, args):
|  52|    |-    """List all projects and the associated directories.
|    |  51|+    def Execute(self, opt, args):
|    |  52|+        """List all projects and the associated directories.
|  53|  53| 
|  54|    |-    This may be possible to do with 'repo forall', but repo newbies have
|  55|    |-    trouble figuring that out.  The idea here is that it should be more
|  56|    |-    discoverable.
|    |  54|+        This may be possible to do with 'repo forall', but repo newbies have
|    |  55|+        trouble figuring that out.  The idea here is that it should be more
|    |  56|+        discoverable.
|  57|  57| 
|  58|    |-    Args:
|  59|    |-      opt: The options.
|  60|    |-      args: Positional args.  Can be a list of projects to list, or empty.
|  61|    |-    """
|    |  58|+        Args:
|    |  59|+          opt: The options.
|    |  60|+          args: Positional args.  Can be a list of projects to list, or empty.
|    |  61|+        """
|  62|  62| 
|  63|    |-    if opt.fullpath and opt.name_only:
|  64|    |-      print('error: cannot combine -f and -n', file=sys.stderr)
|  65|    |-      sys.exit(1)
|    |  63|+        if opt.fullpath and opt.name_only:
|    |  64|+            print('error: cannot combine -f and -n', file=sys.stderr)
|    |  65|+            sys.exit(1)
|  66|  66| 
|  67|    |-    if not opt.regex:
|  68|    |-      projects = self.GetProjects(args, groups=opt.groups)
|  69|    |-    else:
|  70|    |-      projects = self.FindProjects(args)
|    |  67|+        if not opt.regex:
|    |  68|+            projects = self.GetProjects(args, groups=opt.groups)
|    |  69|+        else:
|    |  70|+            projects = self.FindProjects(args)
|  71|  71| 
|  72|    |-    def _getpath(x):
|  73|    |-      if opt.fullpath:
|  74|    |-        return x.worktree
|  75|    |-      return x.relpath
|    |  72|+        def _getpath(x):
|    |  73|+            if opt.fullpath:
|    |  74|+                return x.worktree
|    |  75|+            return x.relpath
|  76|  76| 
|  77|    |-    lines = []
|  78|    |-    for project in projects:
|  79|    |-      if opt.name_only and not opt.path_only:
|  80|    |-        lines.append("%s" % ( project.name))
|  81|    |-      elif opt.path_only and not opt.name_only:
|  82|    |-        lines.append("%s" % (_getpath(project)))
|  83|    |-      else:
|  84|    |-        lines.append("%s : %s" % (_getpath(project), project.name))
|    |  77|+        lines = []
|    |  78|+        for project in projects:
|    |  79|+            if opt.name_only and not opt.path_only:
|    |  80|+                lines.append("%s" % (project.name))
|    |  81|+            elif opt.path_only and not opt.name_only:
|    |  82|+                lines.append("%s" % (_getpath(project)))
|    |  83|+            else:
|    |  84|+                lines.append("%s : %s" % (_getpath(project), project.name))
|  85|  85| 
|  86|    |-    lines.sort()
|  87|    |-    print('\n'.join(lines))
|    |  86|+        lines.sort()
|    |  87|+        print('\n'.join(lines))
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/list.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/manifest.py
|    |++++| /app/subcmds/manifest.py
|  19|  19| 
|  20|  20| from command import PagedCommand
|  21|  21| 
|    |  22|+
|  22|  23| class Manifest(PagedCommand):
|  23|    |-  common = False
|  24|    |-  helpSummary = "Manifest inspection utility"
|  25|    |-  helpUsage = """
|    |  24|+    common = False
|    |  25|+    helpSummary = "Manifest inspection utility"
|    |  26|+    helpUsage = """
|  26|  27| %prog [-o {-|NAME.xml} [-r]]
|  27|  28| """
|  28|  29|   _helpDescription = """
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/manifest.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/manifest.py
|    |++++| /app/subcmds/manifest.py
|  25|  25|   helpUsage = """
|  26|  26| %prog [-o {-|NAME.xml} [-r]]
|  27|  27| """
|  28|    |-  _helpDescription = """
|    |  28|+    _helpDescription = """
|  29|  29| 
|  30|  30| With the -o option, exports the current manifest for inspection.
|  31|  31| The manifest and (if present) local_manifest.xml are combined
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/manifest.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/manifest.py
|    |++++| /app/subcmds/manifest.py
|  34|  34| 
|  35|  35| """
|  36|  36| 
|  37|    |-  @property
|  38|    |-  def helpDescription(self):
|  39|    |-    helptext = self._helpDescription + '\n'
|  40|    |-    r = os.path.dirname(__file__)
|  41|    |-    r = os.path.dirname(r)
|  42|    |-    fd = open(os.path.join(r, 'docs', 'manifest-format.txt'))
|  43|    |-    for line in fd:
|  44|    |-      helptext += line
|  45|    |-    fd.close()
|  46|    |-    return helptext
|    |  37|+    @property
|    |  38|+    def helpDescription(self):
|    |  39|+        helptext = self._helpDescription + '\n'
|    |  40|+        r = os.path.dirname(__file__)
|    |  41|+        r = os.path.dirname(r)
|    |  42|+        fd = open(os.path.join(r, 'docs', 'manifest-format.txt'))
|    |  43|+        for line in fd:
|    |  44|+            helptext += line
|    |  45|+        fd.close()
|    |  46|+        return helptext
|  47|  47| 
|  48|    |-  def _Options(self, p):
|  49|    |-    p.add_option('-r', '--revision-as-HEAD',
|  50|    |-                 dest='peg_rev', action='store_true',
|  51|    |-                 help='Save revisions as current HEAD')
|  52|    |-    p.add_option('--suppress-upstream-revision', dest='peg_rev_upstream',
|  53|    |-                 default=True, action='store_false',
|  54|    |-                 help='If in -r mode, do not write the upstream field.  '
|  55|    |-                 'Only of use if the branch names for a sha1 manifest are '
|  56|    |-                 'sensitive.')
|  57|    |-    p.add_option('-o', '--output-file',
|  58|    |-                 dest='output_file',
|  59|    |-                 default='-',
|  60|    |-                 help='File to save the manifest to',
|  61|    |-                 metavar='-|NAME.xml')
|    |  48|+    def _Options(self, p):
|    |  49|+        p.add_option('-r', '--revision-as-HEAD',
|    |  50|+                     dest='peg_rev', action='store_true',
|    |  51|+                     help='Save revisions as current HEAD')
|    |  52|+        p.add_option('--suppress-upstream-revision', dest='peg_rev_upstream',
|    |  53|+                     default=True, action='store_false',
|    |  54|+                     help='If in -r mode, do not write the upstream field.  '
|    |  55|+                     'Only of use if the branch names for a sha1 manifest are '
|    |  56|+                     'sensitive.')
|    |  57|+        p.add_option('-o', '--output-file',
|    |  58|+                     dest='output_file',
|    |  59|+                     default='-',
|    |  60|+                     help='File to save the manifest to',
|    |  61|+                     metavar='-|NAME.xml')
|  62|  62| 
|  63|    |-  def _Output(self, opt):
|  64|    |-    if opt.output_file == '-':
|  65|    |-      fd = sys.stdout
|  66|    |-    else:
|  67|    |-      fd = open(opt.output_file, 'w')
|  68|    |-    self.manifest.Save(fd,
|  69|    |-                       peg_rev = opt.peg_rev,
|  70|    |-                       peg_rev_upstream = opt.peg_rev_upstream)
|  71|    |-    fd.close()
|  72|    |-    if opt.output_file != '-':
|  73|    |-      print('Saved manifest to %s' % opt.output_file, file=sys.stderr)
|    |  63|+    def _Output(self, opt):
|    |  64|+        if opt.output_file == '-':
|    |  65|+            fd = sys.stdout
|    |  66|+        else:
|    |  67|+            fd = open(opt.output_file, 'w')
|    |  68|+        self.manifest.Save(fd,
|    |  69|+                           peg_rev=opt.peg_rev,
|    |  70|+                           peg_rev_upstream=opt.peg_rev_upstream)
|    |  71|+        fd.close()
|    |  72|+        if opt.output_file != '-':
|    |  73|+            print('Saved manifest to %s' % opt.output_file, file=sys.stderr)
|  74|  74| 
|  75|    |-  def Execute(self, opt, args):
|  76|    |-    if args:
|  77|    |-      self.Usage()
|    |  75|+    def Execute(self, opt, args):
|    |  76|+        if args:
|    |  77|+            self.Usage()
|  78|  78| 
|  79|    |-    if opt.output_file is not None:
|  80|    |-      self._Output(opt)
|  81|    |-      return
|    |  79|+        if opt.output_file is not None:
|    |  80|+            self._Output(opt)
|    |  81|+            return
|  82|  82| 
|  83|    |-    print('error: no operation to perform', file=sys.stderr)
|  84|    |-    print('error: see repo help manifest', file=sys.stderr)
|  85|    |-    sys.exit(1)
|    |  83|+        print('error: no operation to perform', file=sys.stderr)
|    |  84|+        print('error: see repo help manifest', file=sys.stderr)
|    |  85|+        sys.exit(1)
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/manifest.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/status.py
|    |++++| /app/subcmds/status.py
|  16|  16| from command import PagedCommand
|  17|  17| 
|  18|  18| try:
|  19|    |-  import threading as _threading
|    |  19|+    import threading as _threading
|  20|  20| except ImportError:
|  21|    |-  import dummy_threading as _threading
|    |  21|+    import dummy_threading as _threading
|  22|  22| 
|  23|  23| import glob
|  24|  24| 
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/status.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/status.py
|    |++++| /app/subcmds/status.py
|  27|  27| 
|  28|  28| from color import Coloring
|  29|  29| 
|    |  30|+
|  30|  31| class Status(PagedCommand):
|  31|    |-  common = True
|  32|    |-  helpSummary = "Show the working tree status"
|  33|    |-  helpUsage = """
|    |  32|+    common = True
|    |  33|+    helpSummary = "Show the working tree status"
|    |  34|+    helpUsage = """
|  34|  35| %prog [<project>...]
|  35|  36| """
|  36|  37|   helpDescription = """
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/status.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/status.py
|    |++++| /app/subcmds/status.py
|  33|  33|   helpUsage = """
|  34|  34| %prog [<project>...]
|  35|  35| """
|  36|    |-  helpDescription = """
|    |  36|+    helpDescription = """
|  37|  37| '%prog' compares the working tree to the staging area (aka index),
|  38|  38| and the most recent commit on this branch (HEAD), in each project
|  39|  39| specified.  A summary is displayed, one line per file where there
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/status.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/status.py
|    |++++| /app/subcmds/status.py
|  82|  82| 
|  83|  83| """
|  84|  84| 
|  85|    |-  def _Options(self, p):
|  86|    |-    p.add_option('-j', '--jobs',
|  87|    |-                 dest='jobs', action='store', type='int', default=2,
|  88|    |-                 help="number of projects to check simultaneously")
|  89|    |-    p.add_option('-o', '--orphans',
|  90|    |-                 dest='orphans', action='store_true',
|  91|    |-                 help="include objects in working directory outside of repo projects")
|  92|    |-    p.add_option('-q', '--quiet', action='store_true',
|  93|    |-                 help="only print the name of modified projects")
|    |  85|+    def _Options(self, p):
|    |  86|+        p.add_option('-j', '--jobs',
|    |  87|+                     dest='jobs', action='store', type='int', default=2,
|    |  88|+                     help="number of projects to check simultaneously")
|    |  89|+        p.add_option('-o', '--orphans',
|    |  90|+                     dest='orphans', action='store_true',
|    |  91|+                     help="include objects in working directory outside of repo projects")
|    |  92|+        p.add_option('-q', '--quiet', action='store_true',
|    |  93|+                     help="only print the name of modified projects")
|  94|  94| 
|  95|    |-  def _StatusHelper(self, project, clean_counter, sem, quiet):
|  96|    |-    """Obtains the status for a specific project.
|    |  95|+    def _StatusHelper(self, project, clean_counter, sem, quiet):
|    |  96|+        """Obtains the status for a specific project.
|  97|  97| 
|  98|    |-    Obtains the status for a project, redirecting the output to
|  99|    |-    the specified object. It will release the semaphore
| 100|    |-    when done.
|    |  98|+        Obtains the status for a project, redirecting the output to
|    |  99|+        the specified object. It will release the semaphore
|    | 100|+        when done.
| 101| 101| 
| 102|    |-    Args:
| 103|    |-      project: Project to get status of.
| 104|    |-      clean_counter: Counter for clean projects.
| 105|    |-      sem: Semaphore, will call release() when complete.
| 106|    |-      output: Where to output the status.
| 107|    |-    """
| 108|    |-    try:
| 109|    |-      state = project.PrintWorkTreeStatus(quiet=quiet)
| 110|    |-      if state == 'CLEAN':
| 111|    |-        next(clean_counter)
| 112|    |-    finally:
| 113|    |-      sem.release()
|    | 102|+        Args:
|    | 103|+          project: Project to get status of.
|    | 104|+          clean_counter: Counter for clean projects.
|    | 105|+          sem: Semaphore, will call release() when complete.
|    | 106|+          output: Where to output the status.
|    | 107|+        """
|    | 108|+        try:
|    | 109|+            state = project.PrintWorkTreeStatus(quiet=quiet)
|    | 110|+            if state == 'CLEAN':
|    | 111|+                next(clean_counter)
|    | 112|+        finally:
|    | 113|+            sem.release()
| 114| 114| 
| 115|    |-  def _FindOrphans(self, dirs, proj_dirs, proj_dirs_parents, outstring):
| 116|    |-    """find 'dirs' that are present in 'proj_dirs_parents' but not in 'proj_dirs'"""
| 117|    |-    status_header = ' --\t'
| 118|    |-    for item in dirs:
| 119|    |-      if not os.path.isdir(item):
| 120|    |-        outstring.append(''.join([status_header, item]))
| 121|    |-        continue
| 122|    |-      if item in proj_dirs:
| 123|    |-        continue
| 124|    |-      if item in proj_dirs_parents:
| 125|    |-        self._FindOrphans(glob.glob('%s/.*' % item) +
| 126|    |-            glob.glob('%s/*' % item),
| 127|    |-            proj_dirs, proj_dirs_parents, outstring)
| 128|    |-        continue
| 129|    |-      outstring.append(''.join([status_header, item, '/']))
|    | 115|+    def _FindOrphans(self, dirs, proj_dirs, proj_dirs_parents, outstring):
|    | 116|+        """find 'dirs' that are present in 'proj_dirs_parents' but not in 'proj_dirs'"""
|    | 117|+        status_header = ' --\t'
|    | 118|+        for item in dirs:
|    | 119|+            if not os.path.isdir(item):
|    | 120|+                outstring.append(''.join([status_header, item]))
|    | 121|+                continue
|    | 122|+            if item in proj_dirs:
|    | 123|+                continue
|    | 124|+            if item in proj_dirs_parents:
|    | 125|+                self._FindOrphans(glob.glob('%s/.*' % item) +
|    | 126|+                                  glob.glob('%s/*' % item),
|    | 127|+                                  proj_dirs, proj_dirs_parents, outstring)
|    | 128|+                continue
|    | 129|+            outstring.append(''.join([status_header, item, '/']))
| 130| 130| 
| 131|    |-  def Execute(self, opt, args):
| 132|    |-    all_projects = self.GetProjects(args)
| 133|    |-    counter = itertools.count()
|    | 131|+    def Execute(self, opt, args):
|    | 132|+        all_projects = self.GetProjects(args)
|    | 133|+        counter = itertools.count()
| 134| 134| 
| 135|    |-    if opt.jobs == 1:
| 136|    |-      for project in all_projects:
| 137|    |-        state = project.PrintWorkTreeStatus(quiet=opt.quiet)
| 138|    |-        if state == 'CLEAN':
| 139|    |-          next(counter)
| 140|    |-    else:
| 141|    |-      sem = _threading.Semaphore(opt.jobs)
| 142|    |-      threads = []
| 143|    |-      for project in all_projects:
| 144|    |-        sem.acquire()
|    | 135|+        if opt.jobs == 1:
|    | 136|+            for project in all_projects:
|    | 137|+                state = project.PrintWorkTreeStatus(quiet=opt.quiet)
|    | 138|+                if state == 'CLEAN':
|    | 139|+                    next(counter)
|    | 140|+        else:
|    | 141|+            sem = _threading.Semaphore(opt.jobs)
|    | 142|+            threads = []
|    | 143|+            for project in all_projects:
|    | 144|+                sem.acquire()
| 145| 145| 
| 146|    |-        t = _threading.Thread(target=self._StatusHelper,
| 147|    |-                              args=(project, counter, sem, opt.quiet))
| 148|    |-        threads.append(t)
| 149|    |-        t.daemon = True
| 150|    |-        t.start()
| 151|    |-      for t in threads:
| 152|    |-        t.join()
| 153|    |-    if not opt.quiet and len(all_projects) == next(counter):
| 154|    |-      print('nothing to commit (working directory clean)')
|    | 146|+                t = _threading.Thread(target=self._StatusHelper,
|    | 147|+                                      args=(project, counter, sem, opt.quiet))
|    | 148|+                threads.append(t)
|    | 149|+                t.daemon = True
|    | 150|+                t.start()
|    | 151|+            for t in threads:
|    | 152|+                t.join()
|    | 153|+        if not opt.quiet and len(all_projects) == next(counter):
|    | 154|+            print('nothing to commit (working directory clean)')
| 155| 155| 
| 156|    |-    if opt.orphans:
| 157|    |-      proj_dirs = set()
| 158|    |-      proj_dirs_parents = set()
| 159|    |-      for project in self.GetProjects(None, missing_ok=True):
| 160|    |-        proj_dirs.add(project.relpath)
| 161|    |-        (head, _tail) = os.path.split(project.relpath)
| 162|    |-        while head != "":
| 163|    |-          proj_dirs_parents.add(head)
| 164|    |-          (head, _tail) = os.path.split(head)
| 165|    |-      proj_dirs.add('.repo')
|    | 156|+        if opt.orphans:
|    | 157|+            proj_dirs = set()
|    | 158|+            proj_dirs_parents = set()
|    | 159|+            for project in self.GetProjects(None, missing_ok=True):
|    | 160|+                proj_dirs.add(project.relpath)
|    | 161|+                (head, _tail) = os.path.split(project.relpath)
|    | 162|+                while head != "":
|    | 163|+                    proj_dirs_parents.add(head)
|    | 164|+                    (head, _tail) = os.path.split(head)
|    | 165|+            proj_dirs.add('.repo')
| 166| 166| 
| 167|    |-      class StatusColoring(Coloring):
| 168|    |-        def __init__(self, config):
| 169|    |-          Coloring.__init__(self, config, 'status')
| 170|    |-          self.project = self.printer('header', attr = 'bold')
| 171|    |-          self.untracked = self.printer('untracked', fg = 'red')
|    | 167|+            class StatusColoring(Coloring):
| 172| 168| 
| 173|    |-      orig_path = os.getcwd()
| 174|    |-      try:
| 175|    |-        os.chdir(self.manifest.topdir)
|    | 169|+                def __init__(self, config):
|    | 170|+                    Coloring.__init__(self, config, 'status')
|    | 171|+                    self.project = self.printer('header', attr='bold')
|    | 172|+                    self.untracked = self.printer('untracked', fg='red')
| 176| 173| 
| 177|    |-        outstring = []
| 178|    |-        self._FindOrphans(glob.glob('.*') +
| 179|    |-            glob.glob('*'),
| 180|    |-            proj_dirs, proj_dirs_parents, outstring)
|    | 174|+            orig_path = os.getcwd()
|    | 175|+            try:
|    | 176|+                os.chdir(self.manifest.topdir)
| 181| 177| 
| 182|    |-        if outstring:
| 183|    |-          output = StatusColoring(self.manifest.globalConfig)
| 184|    |-          output.project('Objects not within a project (orphans)')
| 185|    |-          output.nl()
| 186|    |-          for entry in outstring:
| 187|    |-            output.untracked(entry)
| 188|    |-            output.nl()
| 189|    |-        else:
| 190|    |-          print('No orphan files or directories')
|    | 178|+                outstring = []
|    | 179|+                self._FindOrphans(glob.glob('.*') +
|    | 180|+                                  glob.glob('*'),
|    | 181|+                                  proj_dirs, proj_dirs_parents, outstring)
| 191| 182| 
| 192|    |-      finally:
| 193|    |-        # Restore CWD.
| 194|    |-        os.chdir(orig_path)
|    | 183|+                if outstring:
|    | 184|+                    output = StatusColoring(self.manifest.globalConfig)
|    | 185|+                    output.project('Objects not within a project (orphans)')
|    | 186|+                    output.nl()
|    | 187|+                    for entry in outstring:
|    | 188|+                        output.untracked(entry)
|    | 189|+                        output.nl()
|    | 190|+                else:
|    | 191|+                    print('No orphan files or directories')
|    | 192|+
|    | 193|+            finally:
|    | 194|+                # Restore CWD.
|    | 195|+                os.chdir(orig_path)
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/status.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/pyversion.py
|    |++++| /app/pyversion.py
|  15|  15| 
|  16|  16| import sys
|  17|  17| 
|    |  18|+
|  18|  19| def is_python3():
|  19|    |-  return sys.version_info[0] == 3

[INFO][02:00:48] Applied 'ShowPatchAction' on 'pyversion.py' from 'PEP8Bear'.
|    |  20|+    return sys.version_info[0] == 3
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/start.py
|    |++++| /app/subcmds/start.py
|  24|  24| from progress import Progress
|  25|  25| from project import SyncBuffer
|  26|  26| 
|    |  27|+
|  27|  28| class Start(Command):
|  28|    |-  common = True
|  29|    |-  helpSummary = "Start a new branch for development"
|  30|    |-  helpUsage = """
|    |  29|+    common = True
|    |  30|+    helpSummary = "Start a new branch for development"
|    |  31|+    helpUsage = """
|  31|  32| %prog <newbranchname> [--all | <project>...]
|  32|  33| """
|  33|  34|   helpDescription = """
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/start.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/start.py
|    |++++| /app/subcmds/start.py
|  30|  30|   helpUsage = """
|  31|  31| %prog <newbranchname> [--all | <project>...]
|  32|  32| """
|  33|    |-  helpDescription = """
|    |  33|+    helpDescription = """
|  34|  34| '%prog' begins a new branch of development, starting from the
|  35|  35| revision specified in the manifest.
|  36|  36| """
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/start.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/start.py
|    |++++| /app/subcmds/start.py
|  35|  35| revision specified in the manifest.
|  36|  36| """
|  37|  37| 
|  38|    |-  def _Options(self, p):
|  39|    |-    p.add_option('--all',
|  40|    |-                 dest='all', action='store_true',
|  41|    |-                 help='begin branch in all projects')
|    |  38|+    def _Options(self, p):
|    |  39|+        p.add_option('--all',
|    |  40|+                     dest='all', action='store_true',
|    |  41|+                     help='begin branch in all projects')
|  42|  42| 
|  43|    |-  def Execute(self, opt, args):
|  44|    |-    if not args:
|  45|    |-      self.Usage()
|    |  43|+    def Execute(self, opt, args):
|    |  44|+        if not args:
|    |  45|+            self.Usage()
|  46|  46| 
|  47|    |-    nb = args[0]
|  48|    |-    if not git.check_ref_format('heads/%s' % nb):
|  49|    |-      print("error: '%s' is not a valid name" % nb, file=sys.stderr)
|  50|    |-      sys.exit(1)
|    |  47|+        nb = args[0]
|    |  48|+        if not git.check_ref_format('heads/%s' % nb):
|    |  49|+            print("error: '%s' is not a valid name" % nb, file=sys.stderr)
|    |  50|+            sys.exit(1)
|  51|  51| 
|  52|    |-    err = []
|  53|    |-    projects = []
|  54|    |-    if not opt.all:
|  55|    |-      projects = args[1:]
|  56|    |-      if len(projects) < 1:
|  57|    |-        projects = ['.',]  # start it in the local project by default
|    |  52|+        err = []
|    |  53|+        projects = []
|    |  54|+        if not opt.all:
|    |  55|+            projects = args[1:]
|    |  56|+            if len(projects) < 1:
|    |  57|+                projects = ['.', ]  # start it in the local project by default
|  58|  58| 
|  59|    |-    all_projects = self.GetProjects(projects,
|  60|    |-                                    missing_ok=bool(self.gitc_manifest))
|    |  59|+        all_projects = self.GetProjects(projects,
|    |  60|+                                        missing_ok=bool(self.gitc_manifest))
|  61|  61| 
|  62|    |-    # This must happen after we find all_projects, since GetProjects may need
|  63|    |-    # the local directory, which will disappear once we save the GITC manifest.
|  64|    |-    if self.gitc_manifest:
|  65|    |-      gitc_projects = self.GetProjects(projects, manifest=self.gitc_manifest,
|  66|    |-                                       missing_ok=True)
|  67|    |-      for project in gitc_projects:
|  68|    |-        if project.old_revision:
|  69|    |-          project.already_synced = True
|  70|    |-        else:
|  71|    |-          project.already_synced = False
|  72|    |-          project.old_revision = project.revisionExpr
|  73|    |-        project.revisionExpr = None
|  74|    |-      # Save the GITC manifest.
|  75|    |-      gitc_utils.save_manifest(self.gitc_manifest)
|    |  62|+        # This must happen after we find all_projects, since GetProjects may need
|    |  63|+        # the local directory, which will disappear once we save the GITC
|    |  64|+        # manifest.
|    |  65|+        if self.gitc_manifest:
|    |  66|+            gitc_projects = self.GetProjects(projects, manifest=self.gitc_manifest,
|    |  67|+                                             missing_ok=True)
|    |  68|+            for project in gitc_projects:
|    |  69|+                if project.old_revision:
|    |  70|+                    project.already_synced = True
|    |  71|+                else:
|    |  72|+                    project.already_synced = False
|    |  73|+                    project.old_revision = project.revisionExpr
|    |  74|+                project.revisionExpr = None
|    |  75|+            # Save the GITC manifest.
|    |  76|+            gitc_utils.save_manifest(self.gitc_manifest)
|  76|  77| 
|  77|    |-      # Make sure we have a valid CWD
|  78|    |-      if not os.path.exists(os.getcwd()):
|  79|    |-        os.chdir(self.manifest.topdir)
|    |  78|+            # Make sure we have a valid CWD
|    |  79|+            if not os.path.exists(os.getcwd()):
|    |  80|+                os.chdir(self.manifest.topdir)
|  80|  81| 
|  81|    |-    pm = Progress('Starting %s' % nb, len(all_projects))
|  82|    |-    for project in all_projects:
|  83|    |-      pm.update()
|    |  82|+        pm = Progress('Starting %s' % nb, len(all_projects))
|    |  83|+        for project in all_projects:
|    |  84|+            pm.update()
|  84|  85| 
|  85|    |-      if self.gitc_manifest:
|  86|    |-        gitc_project = self.gitc_manifest.paths[project.relpath]
|  87|    |-        # Sync projects that have not been opened.
|  88|    |-        if not gitc_project.already_synced:
|  89|    |-          proj_localdir = os.path.join(self.gitc_manifest.gitc_client_dir,
|  90|    |-                                       project.relpath)
|  91|    |-          project.worktree = proj_localdir
|  92|    |-          if not os.path.exists(proj_localdir):
|  93|    |-            os.makedirs(proj_localdir)
|  94|    |-          project.Sync_NetworkHalf()
|  95|    |-          sync_buf = SyncBuffer(self.manifest.manifestProject.config)
|  96|    |-          project.Sync_LocalHalf(sync_buf)
|  97|    |-          project.revisionId = gitc_project.old_revision
|    |  86|+            if self.gitc_manifest:
|    |  87|+                gitc_project = self.gitc_manifest.paths[project.relpath]
|    |  88|+                # Sync projects that have not been opened.
|    |  89|+                if not gitc_project.already_synced:
|    |  90|+                    proj_localdir = os.path.join(self.gitc_manifest.gitc_client_dir,
|    |  91|+                                                 project.relpath)
|    |  92|+                    project.worktree = proj_localdir
|    |  93|+                    if not os.path.exists(proj_localdir):
|    |  94|+                        os.makedirs(proj_localdir)
|    |  95|+                    project.Sync_NetworkHalf()
|    |  96|+                    sync_buf = SyncBuffer(self.manifest.manifestProject.config)
|    |  97|+                    project.Sync_LocalHalf(sync_buf)
|    |  98|+                    project.revisionId = gitc_project.old_revision
|  98|  99| 
|  99|    |-      # If the current revision is a specific SHA1 then we can't push back
| 100|    |-      # to it; so substitute with dest_branch if defined, or with manifest
| 101|    |-      # default revision instead.
| 102|    |-      branch_merge = ''
| 103|    |-      if IsId(project.revisionExpr):
| 104|    |-        if project.dest_branch:
| 105|    |-          branch_merge = project.dest_branch
| 106|    |-        else:
| 107|    |-          branch_merge = self.manifest.default.revisionExpr
|    | 100|+            # If the current revision is a specific SHA1 then we can't push back
|    | 101|+            # to it; so substitute with dest_branch if defined, or with manifest
|    | 102|+            # default revision instead.
|    | 103|+            branch_merge = ''
|    | 104|+            if IsId(project.revisionExpr):
|    | 105|+                if project.dest_branch:
|    | 106|+                    branch_merge = project.dest_branch
|    | 107|+                else:
|    | 108|+                    branch_merge = self.manifest.default.revisionExpr
| 108| 109| 
| 109|    |-      if not project.StartBranch(nb, branch_merge=branch_merge):
| 110|    |-        err.append(project)
| 111|    |-    pm.end()
|    | 110|+            if not project.StartBranch(nb, branch_merge=branch_merge):
|    | 111|+                err.append(project)
|    | 112|+        pm.end()
| 112| 113| 
| 113|    |-    if err:
| 114|    |-      for p in err:
| 115|    |-        print("error: %s/: cannot start %s" % (p.relpath, nb),
| 116|    |-              file=sys.stderr)
| 117|    |-      sys.exit(1)
|    | 114|+        if err:
|    | 115|+            for p in err:
|    | 116|+                print("error: %s/: cannot start %s" % (p.relpath, nb),
|    | 117|+                      file=sys.stderr)
|    | 118|+            sys.exit(1)
[INFO][02:00:48] Applied 'ShowPatchAction' on 'subcmds/start.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
|  23|  23| import subprocess
|  24|  24| import sys
|  25|  25| try:
|  26|    |-  import threading as _threading
|    |  26|+    import threading as _threading
|  27|  27| except ImportError:
|  28|    |-  import dummy_threading as _threading
|    |  28|+    import dummy_threading as _threading
|  29|  29| import time
|  30|  30| 
|  31|  31| from pyversion import is_python3
[INFO][02:00:48] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
|  30|  30| 
|  31|  31| from pyversion import is_python3
|  32|  32| if is_python3():
|  33|    |-  import urllib.request
|  34|    |-  import urllib.error
|    |  33|+    import urllib.request
|    |  34|+    import urllib.error
|  35|  35| else:
|  36|    |-  import urllib2
|  37|    |-  import imp
|  38|    |-  urllib = imp.new_module('urllib')
|  39|    |-  urllib.request = urllib2

|  40|    |-  urllib.error = urllib2
|    |  36|+    import urllib2
|    |  37|+    import imp
|    |  38|+    urllib = imp.new_module('urllib')
|    |  39|+    urllib.request = urllib2
|    |  40|+    urllib.error = urllib2
|  41|  41| 
|  42|  42| from signal import SIGTERM
|  43|  43| from error import GitError, UploadError
[INFO][02:00:48] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
|  43|  43| from error import GitError, UploadError
|  44|  44| from trace import Trace
|  45|  45| if is_python3():
|  46|    |-  from http.client import HTTPException
|    |  46|+    from http.client import HTTPException
|  47|  47| else:
|  48|    |-  from httplib import HTTPException
|    |  48|+    from httplib import HTTPException
|  49|  49| 
|  50|  50| from git_command import GitCommand
|  51|  51| from git_command import ssh_sock
[INFO][02:00:48] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
|  52|  52| from git_command import terminate_ssh_clients
|  53|  53| 
|  54|  54| R_HEADS = 'refs/heads/'
|  55|    |-R_TAGS  = 'refs/tags/'
|    |  55|+R_TAGS = 'refs/tags/'
|  56|  56| ID_RE = re.compile(r'^[0-9a-f]{40}$')
|  57|  57| 
|  58|  58| REVIEW_CACHE = dict()
[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
|  57|  57| 
|  58|  58| REVIEW_CACHE = dict()
|  59|  59| 
|    |  60|+
|  60|  61| def IsId(rev):
|  61|    |-  return ID_RE.match(rev)
|    |  62|+    return ID_RE.match(rev)
|    |  63|+
|  62|  64| 
|  63|  65| def _key(name):

[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|  64|  66|   parts = name.split('.')
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
|  61|  61|   return ID_RE.match(rev)
|  62|  62| 
|  63|  63| def _key(name):
|  64|    |-  parts = name.split('.')
|  65|    |-  if len(parts) < 2:
|  66|    |-    return name.lower()
|  67|    |-  parts[ 0] = parts[ 0].lower()
|  68|    |-  parts[-1] = parts[-1].lower()
|  69|    |-  return '.'.join(parts)
|    |  64|+    parts = name.split('.')
|    |  65|+    if len(parts) < 2:
|    |  66|+        return name.lower()
|    |  67|+    parts[0] = parts[0].lower()
|    |  68|+    parts[-1] = parts[-1].lower()
|    |  69|+    return '.'.join(parts)
|    |  70|+
|  70|  71| 
|  71|  72| class GitConfig(object):
|  72|  73|   _ForUser = None
[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
|  69|  69|   return '.'.join(parts)
|  70|  70| 
|  71|  71| class GitConfig(object):
|  72|    |-  _ForUser = None
|  73|    |-
|  74|    |-  @classmethod
|  75|    |-  def ForUser(cls):
|  76|    |-    if cls._ForUser is None:
|  77|    |-      cls._ForUser = cls(configfile = os.path.expanduser('~/.gitconfig'))
|  78|    |-    return cls._ForUser
|  79|    |-
|  80|    |-  @classmethod
|  81|    |-  def ForRepository(cls, gitdir, defaults=None):
|  82|    |-    return cls(configfile = os.path.join(gitdir, 'config'),
|  83|    |-               defaults = defaults)
|  84|    |-
|  85|    |-  def __init__(self, configfile, defaults=None, jsonFile=None):
|  86|    |-    self.file = configfile
|  87|    |-    self.defaults = defaults
|  88|    |-    self._cache_dict = None
|  89|    |-    self._section_dict = None
|  90|    |-    self._remotes = {}
|  91|    |-    self._branches = {}
|  92|    |-
|  93|    |-    self._json = jsonFile
|  94|    |-    if self._json is None:
|  95|    |-      self._json = os.path.join(
|  96|    |-        os.path.dirname(self.file),
|  97|    |-        '.repo_' + os.path.basename(self.file) + '.json')
|  98|    |-
|  99|    |-  def Has(self, name, include_defaults = True):
| 100|    |-    """Return true if this configuration file has the key.
|    |  72|+    _ForUser = None
|    |  73|+
|    |  74|+    @classmethod
|    |  75|+    def ForUser(cls):
|    |  76|+        if cls._ForUser is None:
|    |  77|+            cls._ForUser = cls(configfile=os.path.expanduser('~/.gitconfig'))
|    |  78|+        return cls._ForUser
|    |  79|+
|    |  80|+    @classmethod
|    |  81|+    def ForRepository(cls, gitdir, defaults=None):
|    |  82|+        return cls(configfile=os.path.join(gitdir, 'config'),
|    |  83|+                   defaults=defaults)
|    |  84|+
|    |  85|+    def __init__(self, configfile, defaults=None, jsonFile=None):
|    |  86|+        self.file = configfile
|    |  87|+        self.defaults = defaults
|    |  88|+        self._cache_dict = None
|    |  89|+        self._section_dict = None
|    |  90|+        self._remotes = {}
|    |  91|+        self._branches = {}
|    |  92|+
|    |  93|+        self._json = jsonFile
|    |  94|+        if self._json is None:
|    |  95|+            self._json = os.path.join(
|    |  96|+              os.path.dirname(self.file),
|    |  97|+              '.repo_' + os.path.basename(self.file) + '.json')
|    |  98|+
|    |  99|+    def Has(self, name, include_defaults=True):
|    | 100|+        """Return true if this configuration file has the key.
|    | 101|+        """
|    | 102|+        if _key(name) in self._cache:
|    | 103|+            return True
|    | 104|+        if include_defaults and self.defaults:
|    | 105|+            return self.defaults.Has(name, include_defaults=True)
|    | 106|+        return False
|    | 107|+
|    | 108|+    def GetBoolean(self, name):
|    | 109|+        """Returns a boolean from the configuration file.
|    | 110|+           None : The value was not defined, or is not a boolean.
|    | 111|+           True : The value was set to true or yes.
|    | 112|+           False: The value was set to false or no.
|    | 113|+        """
|    | 114|+        v = self.GetString(name)
|    | 115|+        if v is None:
|    | 116|+            return None
|    | 117|+        v = v.lower()
|    | 118|+        if v in ('true', 'yes'):
|    | 119|+            return True
|    | 120|+        if v in ('false', 'no'):
|    | 121|+            return False
|    | 122|+        return None
|    | 123|+
|    | 124|+    def GetString(self, name, all_keys=False):
|    | 125|+        """Get the first value for a key, or None if it is not defined.
|    | 126|+
|    | 127|+           This configuration file is used first, if the key is not
|    | 128|+           defined or all_keys = True then the defaults are also searched.
|    | 129|+        """
|    | 130|+        try:
|    | 131|+            v = self._cache[_key(name)]
|    | 132|+        except KeyError:
|    | 133|+            if self.defaults:
|    | 134|+                return self.defaults.GetString(name, all_keys=all_keys)
|    | 135|+            v = []
|    | 136|+
|    | 137|+        if not all_keys:
|    | 138|+            if v:
|    | 139|+                return v[0]
|    | 140|+            return None
|    | 141|+
|    | 142|+        r = []
|    | 143|+        r.extend(v)
|    | 144|+        if self.defaults:
|    | 145|+            r.extend(self.defaults.GetString(name, all_keys=True))
|    | 146|+        return r
|    | 147|+
|    | 148|+    def SetString(self, name, value):
|    | 149|+        """Set the value(s) for a key.
|    | 150|+           Only this configuration file is modified.
|    | 151|+
|    | 152|+           The supplied value should be either a string,
|    | 153|+           or a list of strings (to store multiple values).
|    | 154|+        """
|    | 155|+        key = _key(name)
|    | 156|+
|    | 157|+        try:
|    | 158|+            old = self._cache[key]
|    | 159|+        except KeyError:
|    | 160|+            old = []
|    | 161|+
|    | 162|+        if value is None:
|    | 163|+            if old:
|    | 164|+                del self._cache[key]
|    | 165|+                self._do('--unset-all', name)
|    | 166|+
|    | 167|+        elif isinstance(value, list):
|    | 168|+            if len(value) == 0:
|    | 169|+                self.SetString(name, None)
|    | 170|+
|    | 171|+            elif len(value) == 1:
|    | 172|+                self.SetString(name, value[0])
|    | 173|+
|    | 174|+            elif old != value:
|    | 175|+                self._cache[key] = list(value)
|    | 176|+                self._do('--replace-all', name, value[0])
|    | 177|+                for i in range(1, len(value)):
|    | 178|+                    self._do('--add', name, value[i])
|    | 179|+
|    | 180|+        elif len(old) != 1 or old[0] != value:
|    | 181|+            self._cache[key] = [value]
|    | 182|+            self._do('--replace-all', name, value)
|    | 183|+
|    | 184|+    def GetRemote(self, name):
|    | 185|+        """Get the remote.$name.* configuration values as an object.
|    | 186|+        """
|    | 187|+        try:
|    | 188|+            r = self._remotes[name]
|    | 189|+        except KeyError:
|    | 190|+            r = Remote(self, name)
|    | 191|+            self._remotes[r.name] = r
|    | 192|+        return r
|    | 193|+
|    | 194|+    def GetBranch(self, name):
|    | 195|+        """Get the branch.$name.* configuration values as an object.
|    | 196|+        """
|    | 197|+        try:
|    | 198|+            b = self._branches[name]
|    | 199|+        except KeyError:
|    | 200|+            b = Branch(self, name)
|    | 201|+            self._branches[b.name] = b
|    | 202|+        return b
|    | 203|+
|    | 204|+    def GetSubSections(self, section):
|    | 205|+        """List all subsection names matching $section.*.*
|    | 206|+        """
|    | 207|+        return self._sections.get(section, set())
|    | 208|+
|    | 209|+    def HasSection(self, section, subsection=''):
|    | 210|+        """Does at least one key in section.subsection exist?
|    | 211|+        """
|    | 212|+        try:
|    | 213|+            return subsection in self._sections[section]
|    | 214|+        except KeyError:
|    | 215|+            return False
|    | 216|+
|    | 217|+    def UrlInsteadOf(self, url):
|    | 218|+        """Resolve any url.*.insteadof references.
|    | 219|+        """
|    | 220|+        for new_url in self.GetSubSections('url'):
|    | 221|+            for old_url in self.GetString('url.%s.insteadof' % new_url, True):
|    | 222|+                if old_url is not None and url.startswith(old_url):
|    | 223|+                    return new_url + url[len(old_url):]
|    | 224|+        return url
|    | 225|+
|    | 226|+    @property
|    | 227|+    def _sections(self):
|    | 228|+        d = self._section_dict
|    | 229|+        if d is None:
|    | 230|+            d = {}
|    | 231|+            for name in self._cache.keys():
|    | 232|+                p = name.split('.')
|    | 233|+                if 2 == len(p):
|    | 234|+                    section = p[0]
|    | 235|+                    subsect = ''
|    | 236|+                else:
|    | 237|+                    section = p[0]
|    | 238|+                    subsect = '.'.join(p[1:-1])
|    | 239|+                if section not in d:
|    | 240|+                    d[section] = set()
|    | 241|+                d[section].add(subsect)
|    | 242|+                self._section_dict = d
|    | 243|+        return d
|    | 244|+
|    | 245|+    @property
|    | 246|+    def _cache(self):
|    | 247|+        if self._cache_dict is None:
|    | 248|+            self._cache_dict = self._Read()
|    | 249|+        return self._cache_dict
|    | 250|+
|    | 251|+    def _Read(self):
|    | 252|+        d = self._ReadJson()
|    | 253|+        if d is None:
|    | 254|+            d = self._ReadGit()
|    | 255|+            self._SaveJson(d)
|    | 256|+        return d
|    | 257|+
|    | 258|+    def _ReadJson(self):
|    | 259|+        try:
|    | 260|+            if os.path.getmtime(self._json) \
|    | 261|+                    <= os.path.getmtime(self.file):
|    | 262|+                os.remove(self._json)
|    | 263|+                return None
|    | 264|+        except OSError:
|    | 265|+            return None
|    | 266|+        try:
|    | 267|+            Trace(': parsing %s', self.file)
|    | 268|+            fd = open(self._json)
|    | 269|+            try:
|    | 270|+                return json.load(fd)
|    | 271|+            finally:
|    | 272|+                fd.close()
|    | 273|+        except (IOError, ValueError):
|    | 274|+            os.remove(self._json)
|    | 275|+            return None
|    | 276|+
|    | 277|+    def _SaveJson(self, cache):
|    | 278|+        try:
|    | 279|+            fd = open(self._json, 'w')
|    | 280|+            try:
|    | 281|+                json.dump(cache, fd, indent=2)
|    | 282|+            finally:
|    | 283|+                fd.close()
|    | 284|+        except (IOError, TypeError):
|    | 285|+            if os.path.exists(self._json):
|    | 286|+                os.remove(self._json)
|    | 287|+
|    | 288|+    def _ReadGit(self):
|    | 289|+        """
|    | 290|+        Read configuration data from git.
|    | 291|+
|    | 292|+        This internal method populates the GitConfig cache.
|    | 293|+
|    | 294|+        """
|    | 295|+        c = {}
|    | 296|+        d = self._do('--null', '--list')
|    | 297|+        if d is None:
|    | 298|+            return c
|    | 299|+        for line in d.decode('utf-8').rstrip('\0').split('\0'):  # pylint: disable=W1401
|    | 300|+                                                                 # Backslash is not anomalous
|    | 301|+            if '\n' in line:
|    | 302|+                key, val = line.split('\n', 1)
|    | 303|+            else:
|    | 304|+                key = line
|    | 305|+                val = None
|    | 306|+
|    | 307|+            if key in c:
|    | 308|+                c[key].append(val)
|    | 309|+            else:
|    | 310|+                c[key] = [val]
|    | 311|+
|    | 312|+        return c
|    | 313|+
|    | 314|+    def _do(self, *args):
|    | 315|+        command = ['config', '--file', self.file]
|    | 316|+        command.extend(args)
|    | 317|+
|    | 318|+        p = GitCommand(None,
|    | 319|+                       command,
|    | 320|+                       capture_stdout=True,
|    | 321|+                       capture_stderr=True)
|    | 322|+        if p.Wait() == 0:
|    | 323|+            return p.stdout
|    | 324|+        else:
|    | 325|+            GitError('git config %s: %s' % (str(args), p.stderr))
|    | 326|+
|    | 327|+
|    | 328|+class RefSpec(object):
|    | 329|+    """A Git refspec line, split into its components:
|    | 330|+
|    | 331|+        forced:  True if the line starts with '+'
|    | 332|+        src:     Left side of the line
|    | 333|+        dst:     Right side of the line
| 101| 334|     """
| 102|    |-    if _key(name) in self._cache:
| 103|    |-      return True
| 104|    |-    if include_defaults and self.defaults:
| 105|    |-      return self.defaults.Has(name, include_defaults = True)
| 106|    |-    return False
| 107|    |-
| 108|    |-  def GetBoolean(self, name):
| 109|    |-    """Returns a boolean from the configuration file.
| 110|    |-       None : The value was not defined, or is not a boolean.
| 111|    |-       True : The value was set to true or yes.
| 112|    |-       False: The value was set to false or no.
| 113|    |-    """
| 114|    |-    v = self.GetString(name)
| 115|    |-    if v is None:
| 116|    |-      return None
| 117|    |-    v = v.lower()
| 118|    |-    if v in ('true', 'yes'):
| 119|    |-      return True
| 120|    |-    if v in ('false', 'no'):
| 121|    |-      return False
| 122|    |-    return None
| 123|    |-
| 124|    |-  def GetString(self, name, all_keys=False):
| 125|    |-    """Get the first value for a key, or None if it is not defined.
| 126|    |-
| 127|    |-       This configuration file is used first, if the key is not
| 128|    |-       defined or all_keys = True then the defaults are also searched.
| 129|    |-    """
| 130|    |-    try:
| 131|    |-      v = self._cache[_key(name)]
| 132|    |-    except KeyError:
| 133|    |-      if self.defaults:
| 134|    |-        return self.defaults.GetString(name, all_keys = all_keys)
| 135|    |-      v = []
| 136|    |-
| 137|    |-    if not all_keys:
| 138|    |-      if v:
| 139|    |-        return v[0]
| 140|    |-      return None
| 141|    |-
| 142|    |-    r = []
| 143|    |-    r.extend(v)
| 144|    |-    if self.defaults:
| 145|    |-      r.extend(self.defaults.GetString(name, all_keys = True))
| 146|    |-    return r
| 147|    |-
| 148|    |-  def SetString(self, name, value):
| 149|    |-    """Set the value(s) for a key.
| 150|    |-       Only this configuration file is modified.
| 151|    |-
| 152|    |-       The supplied value should be either a string,
| 153|    |-       or a list of strings (to store multiple values).
| 154|    |-    """
| 155|    |-    key = _key(name)
| 156|    |-
| 157|    |-    try:
| 158|    |-      old = self._cache[key]
| 159|    |-    except KeyError:
| 160|    |-      old = []
| 161|    |-
| 162|    |-    if value is None:
| 163|    |-      if old:
| 164|    |-        del self._cache[key]
| 165|    |-        self._do('--unset-all', name)
| 166|    |-
| 167|    |-    elif isinstance(value, list):
| 168|    |-      if len(value) == 0:
| 169|    |-        self.SetString(name, None)
| 170|    |-
| 171|    |-      elif len(value) == 1:
| 172|    |-        self.SetString(name, value[0])
| 173|    |-
| 174|    |-      elif old != value:
| 175|    |-        self._cache[key] = list(value)
| 176|    |-        self._do('--replace-all', name, value[0])
| 177|    |-        for i in range(1, len(value)):
| 178|    |-          self._do('--add', name, value[i])
| 179|    |-
| 180|    |-    elif len(old) != 1 or old[0] != value:
| 181|    |-      self._cache[key] = [value]
| 182|    |-      self._do('--replace-all', name, value)
| 183|    |-
| 184|    |-  def GetRemote(self, name):
| 185|    |-    """Get the remote.$name.* configuration values as an object.
| 186|    |-    """
| 187|    |-    try:
| 188|    |-      r = self._remotes[name]
| 189|    |-    except KeyError:
| 190|    |-      r = Remote(self, name)
| 191|    |-      self._remotes[r.name] = r
| 192|    |-    return r
| 193|    |-
| 194|    |-  def GetBranch(self, name):
| 195|    |-    """Get the branch.$name.* configuration values as an object.
| 196|    |-    """
| 197|    |-    try:
| 198|    |-      b = self._branches[name]
| 199|    |-    except KeyError:
| 200|    |-      b = Branch(self, name)
| 201|    |-      self._branches[b.name] = b
| 202|    |-    return b
| 203|    |-
| 204|    |-  def GetSubSections(self, section):
| 205|    |-    """List all subsection names matching $section.*.*
| 206|    |-    """
| 207|    |-    return self._sections.get(section, set())
| 208|    |-
| 209|    |-  def HasSection(self, section, subsection = ''):
| 210|    |-    """Does at least one key in section.subsection exist?
| 211|    |-    """
| 212|    |-    try:
| 213|    |-      return subsection in self._sections[section]
| 214|    |-    except KeyError:
| 215|    |-      return False
| 216|    |-
| 217|    |-  def UrlInsteadOf(self, url):
| 218|    |-    """Resolve any url.*.insteadof references.
| 219|    |-    """
| 220|    |-    for new_url in self.GetSubSections('url'):
| 221|    |-      for old_url in self.GetString('url.%s.insteadof' % new_url, True):
| 222|    |-        if old_url is not None and url.startswith(old_url):
| 223|    |-          return new_url + url[len(old_url):]
| 224|    |-    return url
| 225|    |-
| 226|    |-  @property
| 227|    |-  def _sections(self):
| 228|    |-    d = self._section_dict
| 229|    |-    if d is None:
| 230|    |-      d = {}
| 231|    |-      for name in self._cache.keys():
| 232|    |-        p = name.split('.')
| 233|    |-        if 2 == len(p):
| 234|    |-          section = p[0]
| 235|    |-          subsect = ''
|    | 335|+
|    | 336|+    @classmethod
|    | 337|+    def FromString(cls, rs):
|    | 338|+        lhs, rhs = rs.split(':', 2)
|    | 339|+        if lhs.startswith('+'):
|    | 340|+            lhs = lhs[1:]
|    | 341|+            forced = True
| 236| 342|         else:
| 237|    |-          section = p[0]
| 238|    |-          subsect = '.'.join(p[1:-1])
| 239|    |-        if section not in d:
| 240|    |-          d[section] = set()
| 241|    |-        d[section].add(subsect)
| 242|    |-        self._section_dict = d
| 243|    |-    return d
| 244|    |-
| 245|    |-  @property
| 246|    |-  def _cache(self):
| 247|    |-    if self._cache_dict is None:
| 248|    |-      self._cache_dict = self._Read()
| 249|    |-    return self._cache_dict
| 250|    |-
| 251|    |-  def _Read(self):
| 252|    |-    d = self._ReadJson()
| 253|    |-    if d is None:
| 254|    |-      d = self._ReadGit()
| 255|    |-      self._SaveJson(d)
| 256|    |-    return d
| 257|    |-
| 258|    |-  def _ReadJson(self):
| 259|    |-    try:
| 260|    |-      if os.path.getmtime(self._json) \
| 261|    |-      <= os.path.getmtime(self.file):
| 262|    |-        os.remove(self._json)
| 263|    |-        return None
| 264|    |-    except OSError:
| 265|    |-      return None
| 266|    |-    try:
| 267|    |-      Trace(': parsing %s', self.file)
| 268|    |-      fd = open(self._json)
| 269|    |-      try:
| 270|    |-        return json.load(fd)
| 271|    |-      finally:
| 272|    |-        fd.close()
| 273|    |-    except (IOError, ValueError):
| 274|    |-      os.remove(self._json)
| 275|    |-      return None
| 276|    |-
| 277|    |-  def _SaveJson(self, cache):
| 278|    |-    try:
| 279|    |-      fd = open(self._json, 'w')
| 280|    |-      try:
| 281|    |-        json.dump(cache, fd, indent=2)
| 282|    |-      finally:
| 283|    |-        fd.close()
| 284|    |-    except (IOError, TypeError):
| 285|    |-      if os.path.exists(self._json):
| 286|    |-        os.remove(self._json)
| 287|    |-
| 288|    |-  def _ReadGit(self):
| 289|    |-    """
| 290|    |-    Read configuration data from git.
| 291|    |-
| 292|    |-    This internal method populates the GitConfig cache.
| 293|    |-
| 294|    |-    """
| 295|    |-    c = {}
| 296|    |-    d = self._do('--null', '--list')
| 297|    |-    if d is None:
| 298|    |-      return c
| 299|    |-    for line in d.decode('utf-8').rstrip('\0').split('\0'):  # pylint: disable=W1401
| 300|    |-                                                             # Backslash is not anomalous
| 301|    |-      if '\n' in line:
| 302|    |-        key, val = line.split('\n', 1)
| 303|    |-      else:
| 304|    |-        key = line
| 305|    |-        val = None
| 306|    |-
| 307|    |-      if key in c:
| 308|    |-        c[key].append(val)
| 309|    |-      else:
| 310|    |-        c[key] = [val]
| 311|    |-
| 312|    |-    return c
| 313|    |-
| 314|    |-  def _do(self, *args):
| 315|    |-    command = ['config', '--file', self.file]
| 316|    |-    command.extend(args)
| 317|    |-
| 318|    |-    p = GitCommand(None,
| 319|    |-                   command,
| 320|    |-                   capture_stdout = True,
| 321|    |-                   capture_stderr = True)
| 322|    |-    if p.Wait() == 0:
| 323|    |-      return p.stdout
| 324|    |-    else:
| 325|    |-      GitError('git config %s: %s' % (str(args), p.stderr))
| 326|    |-
| 327|    |-
| 328|    |-class RefSpec(object):
| 329|    |-  """A Git refspec line, split into its components:
| 330|    |-
| 331|    |-      forced:  True if the line starts with '+'
| 332|    |-      src:     Left side of the line
| 333|    |-      dst:     Right side of the line
| 334|    |-  """
| 335|    |-
| 336|    |-  @classmethod
| 337|    |-  def FromString(cls, rs):
| 338|    |-    lhs, rhs = rs.split(':', 2)
| 339|    |-    if lhs.startswith('+'):
| 340|    |-      lhs = lhs[1:]
| 341|    |-      forced = True
| 342|    |-    else:
| 343|    |-      forced = False
| 344|    |-    return cls(forced, lhs, rhs)
| 345|    |-
| 346|    |-  def __init__(self, forced, lhs, rhs):
| 347|    |-    self.forced = forced
| 348|    |-    self.src = lhs
| 349|    |-    self.dst = rhs
| 350|    |-
| 351|    |-  def SourceMatches(self, rev):
| 352|    |-    if self.src:
| 353|    |-      if rev == self.src:
| 354|    |-        return True
| 355|    |-      if self.src.endswith('/*') and rev.startswith(self.src[:-1]):
| 356|    |-        return True
| 357|    |-    return False
| 358|    |-
| 359|    |-  def DestMatches(self, ref):
| 360|    |-    if self.dst:
| 361|    |-      if ref == self.dst:
| 362|    |-        return True
| 363|    |-      if self.dst.endswith('/*') and ref.startswith(self.dst[:-1]):
| 364|    |-        return True
| 365|    |-    return False
| 366|    |-
| 367|    |-  def MapSource(self, rev):
| 368|    |-    if self.src.endswith('/*'):
| 369|    |-      return self.dst[:-1] + rev[len(self.src) - 1:]
| 370|    |-    return self.dst
| 371|    |-
| 372|    |-  def __str__(self):
| 373|    |-    s = ''
| 374|    |-    if self.forced:
| 375|    |-      s += '+'
| 376|    |-    if self.src:
| 377|    |-      s += self.src
| 378|    |-    if self.dst:
| 379|    |-      s += ':'
| 380|    |-      s += self.dst
| 381|    |-    return s
|    | 343|+            forced = False
|    | 344|+        return cls(forced, lhs, rhs)
|    | 345|+
|    | 346|+    def __init__(self, forced, lhs, rhs):
|    | 347|+        self.forced = forced
|    | 348|+        self.src = lhs
|    | 349|+        self.dst = rhs
|    | 350|+
|    | 351|+    def SourceMatches(self, rev):
|    | 352|+        if self.src:
|    | 353|+            if rev == self.src:
|    | 354|+                return True
|    | 355|+            if self.src.endswith('/*') and rev.startswith(self.src[:-1]):
|    | 356|+                return True
|    | 357|+        return False
|    | 358|+
|    | 359|+    def DestMatches(self, ref):
|    | 360|+        if self.dst:
|    | 361|+            if ref == self.dst:
|    | 362|+                return True
|    | 363|+            if self.dst.endswith('/*') and ref.startswith(self.dst[:-1]):
|    | 364|+                return True
|    | 365|+        return False
|    | 366|+
|    | 367|+    def MapSource(self, rev):
|    | 368|+        if self.src.endswith('/*'):
|    | 369|+            return self.dst[:-1] + rev[len(self.src) - 1:]
|    | 370|+        return self.dst
|    | 371|+
|    | 372|+    def __str__(self):
|    | 373|+        s = ''
|    | 374|+        if self.forced:
|    | 375|+            s += '+'
|    | 376|+        if self.src:
|    | 377|+            s += self.src
|    | 378|+        if self.dst:
|    | 379|+            s += ':'
|    | 380|+            s += self.dst
|    | 381|+        return s
| 382| 382| 
| 383| 383| 
| 384| 384| _master_processes = []
[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
| 386| 386| _ssh_master = True
| 387| 387| _master_keys_lock = None
| 388| 388| 
|    | 389|+
| 389| 390| def init_ssh():
| 390|    |-  """Should be called once at the start of repo to init ssh master handling.
| 391|    |-
| 392|    |-  At the moment, all we do is to create our lock.
| 393|    |-  """
| 394|    |-  global _master_keys_lock
| 395|    |-  assert _master_keys_lock is None, "Should only call init_ssh once"
| 396|    |-  _master_keys_lock = _threading.Lock()
|    | 391|+    """Should be called once at the start of repo to init ssh master handling.
|    | 392|+
|    | 393|+    At the moment, all we do is to create our lock.
|    | 394|+    """
|    | 395|+    global _master_keys_lock
|    | 396|+    assert _master_keys_lock is None, "Should only call init_ssh once"
|    | 397|+    _master_keys_lock = _threading.Lock()
|    | 398|+
| 397| 399| 
| 398| 400| def _open_ssh(host, port=None):
| 399| 401|   global _ssh_master
[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | 
The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
| 396| 396|   _master_keys_lock = _threading.Lock()
| 397| 397| 
| 398| 398| def _open_ssh(host, port=None):
| 399|    |-  global _ssh_master
| 400|    |-
| 401|    |-  # Acquire the lock.  This is needed to prevent opening multiple masters for
| 402|    |-  # the same host when we're running "repo sync -jN" (for N > 1) _and_ the
| 403|    |-  # manifest <remote fetch="ssh://xyz"> specifies a different host from the
| 404|    |-  # one that was passed to repo init.
| 405|    |-  _master_keys_lock.acquire()
| 406|    |-  try:
| 407|    |-
| 408|    |-    # Check to see whether we already think that the master is running; if we
| 409|    |-    # think it's already running, return right away.
| 410|    |-    if port is not None:
| 411|    |-      key = '%s:%s' % (host, port)
| 412|    |-    else:
| 413|    |-      key = host
| 414|    |-
| 415|    |-    if key in _master_keys:
| 416|    |-      return True
| 417|    |-
| 418|    |-    if not _ssh_master \
| 419|    |-    or 'GIT_SSH' in os.environ \
| 420|    |-    or sys.platform in ('win32', 'cygwin'):
| 421|    |-      # failed earlier, or cygwin ssh can't do this
| 422|    |-      #
| 423|    |-      return False
| 424|    |-
| 425|    |-    # We will make two calls to ssh; this is the common part of both calls.
| 426|    |-    command_base = ['ssh',
| 427|    |-                     '-o','ControlPath %s' % ssh_sock(),
| 428|    |-                     host]
| 429|    |-    if port is not None:
| 430|    |-      command_base[1:1] = ['-p', str(port)]
| 431|    |-
| 432|    |-    # Since the key wasn't in _master_keys, we think that master isn't running.
| 433|    |-    # ...but before actually starting a master, we'll double-check.  This can
| 434|    |-    # be important because we can't tell that that 'git@myhost.com' is the same
| 435|    |-    # as 'myhost.com' where "User git" is setup in the user's ~/.ssh/config file.
| 436|    |-    check_command = command_base + ['-O','check']
| 437|    |-    try:
| 438|    |-      Trace(': %s', ' '.join(check_command))
| 439|    |-      check_process = subprocess.Popen(check_command,
| 440|    |-                                       stdout=subprocess.PIPE,
| 441|    |-                                       stderr=subprocess.PIPE)
| 442|    |-      check_process.communicate() # read output, but ignore it...
| 443|    |-      isnt_running = check_process.wait()
| 444|    |-
| 445|    |-      if not isnt_running:
| 446|    |-        # Our double-check found that the master _was_ infact running.  Add to
| 447|    |-        # the list of keys.
|    | 399|+    global _ssh_master
|    | 400|+
|    | 401|+    # Acquire the lock.  This is needed to prevent opening multiple masters for
|    | 402|+    # the same host when we're running "repo sync -jN" (for N > 1) _and_ the
|    | 403|+    # manifest <remote fetch="ssh://xyz"> specifies a different host from the
|    | 404|+    # one that was passed to repo init.
|    | 405|+    _master_keys_lock.acquire()
|    | 406|+    try:
|    | 407|+
|    | 408|+        # Check to see whether we already think that the master is running; if we
|    | 409|+        # think it's already running, return right away.
|    | 410|+        if port is not None:
|    | 411|+            key = '%s:%s' % (host, port)
|    | 412|+        else:
|    | 413|+            key = host
|    | 414|+
|    | 415|+        if key in _master_keys:
|    | 416|+            return True
|    | 417|+
|    | 418|+        if not _ssh_master \
|    | 419|+                or 'GIT_SSH' in os.environ \
|    | 420|+                or sys.platform in ('win32', 'cygwin'):
|    | 421|+            # failed earlier, or cygwin ssh can't do this
|    | 422|+            #
|    | 423|+            return False
|    | 424|+
|    | 425|+        # We will make two calls to ssh; this is the common part of both calls.
|    | 426|+        command_base = ['ssh',
|    | 427|+                        '-o', 'ControlPath %s' % ssh_sock(),
|    | 428|+                        host]
|    | 429|+        if port is not None:
|    | 430|+            command_base[1:1] = ['-p', str(port)]
|    | 431|+
|    | 432|+        # Since the key wasn't in _master_keys, we think that master isn't running.
|    | 433|+        # ...but before actually starting a master, we'll double-check.  This can
|    | 434|+        # be important because we can't tell that that 'git@myhost.com' is the same
|    | 435|+        # as 'myhost.com' where "User git" is setup in the user's ~/.ssh/config
|    | 436|+        # file.
|    | 437|+        check_command = command_base + ['-O', 'check']
|    | 438|+        try:
|    | 439|+            Trace(': %s', ' '.join(check_command))
|    | 440|+            check_process = subprocess.Popen(check_command,
|    | 441|+                                             stdout=subprocess.PIPE,
|    | 442|+                                             stderr=subprocess.PIPE)
|    | 443|+            check_process.communicate()  # read output, but ignore it...
|    | 444|+            isnt_running = check_process.wait()
|    | 445|+
|    | 446|+            if not isnt_running:
|    | 447|+                # Our double-check found that the master _was_ infact running.  Add to
|    | 448|+                # the list of keys.
|    | 449|+                _master_keys.add(key)
|    | 450|+                return True
|    | 451|+        except Exception:
|    | 452|+            # Ignore excpetions.  We we will fall back to the normal command and print
|    | 453|+            # to the log there.
|    | 454|+            pass
|    | 455|+
|    | 456|+        command = command_base[:1] + \
|    | 457|+            ['-M', '-N'] + \
|    | 458|+            command_base[1:]
|    | 459|+        try:
|    | 460|+            Trace(': %s', ' '.join(command))
|    | 461|+            p = subprocess.Popen(command)
|    | 462|+        except Exception as e:
|    | 463|+            _ssh_master = False
|    | 464|+            print('\nwarn: cannot enable ssh control master for %s:%s\n%s'
|    | 465|+                  % (host, port, str(e)), file=sys.stderr)
|    | 466|+            return False
|    | 467|+
|    | 468|+        time.sleep(1)
|    | 469|+        ssh_died = (p.poll() is not None)
|    | 470|+        if ssh_died:
|    | 471|+            return False
|    | 472|+
|    | 473|+        _master_processes.append(p)
| 448| 474|         _master_keys.add(key)
| 449| 475|         return True
| 450| 476|     except Exception:
[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
| 447| 447|         # the list of keys.
| 448| 448|         _master_keys.add(key)
| 449| 449|         return True
| 450|    |-    except Exception:
| 451|    |-      # Ignore excpetions.  We we will fall back to the normal command and print
| 452|    |-      # to the log there.
| 453|    |-      pass
| 454|    |-
| 455|    |-    command = command_base[:1] + \
| 456|    |-              ['-M', '-N'] + \
| 457|    |-              command_base[1:]
| 458|    |-    try:
| 459|    |-      Trace(': %s', ' '.join(command))
| 460|    |-      p = subprocess.Popen(command)
| 461|    |-    except Exception as e:
| 462|    |-      _ssh_master = False
| 463|    |-      print('\nwarn: cannot enable ssh control master for %s:%s\n%s'
| 464|    |-             % (host,port, str(e)), file=sys.stderr)
| 465|    |-      return False
| 466|    |-
| 467|    |-    time.sleep(1)
| 468|    |-    ssh_died = (p.poll() is not None)
| 469|    |-    if ssh_died:
| 470|    |-      return False
| 471|    |-
| 472|    |-    _master_processes.append(p)
| 473|    |-    _master_keys.add(key)
| 474|    |-    return True
| 475|    |-  finally:
| 476|    |-    _master_keys_lock.release()
|    | 450|+    finally:
|    | 451|+        _master_keys_lock.release()
|    | 452|+
| 477| 453| 
| 478| 454| def close_ssh():
| 479| 455|   global _master_keys_lock
[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
| 476| 476|     _master_keys_lock.release()
| 477| 477| 
| 478| 478| def close_ssh():
| 479|    |-  global _master_keys_lock
| 480|    |-
| 481|    |-  terminate_ssh_clients()
| 482|    |-
| 483|    |-  for p in _master_processes:
| 484|    |-    try:
| 485|    |-      os.kill(p.pid, SIGTERM)
| 486|    |-      p.wait()
| 487|    |-    except OSError:
| 488|    |-      pass
| 489|    |-  del _master_processes[:]
| 490|    |-  _master_keys.clear()
| 491|    |-
| 492|    |-  d = ssh_sock(create=False)
| 493|    |-  if d:
| 494|    |-    try:
| 495|    |-      os.rmdir(os.path.dirname(d))
| 496|    |-    except OSError:
| 497|    |-      pass
| 498|    |-
| 499|    |-  # We're done with the lock, so we can delete it.
| 500|    |-  _master_keys_lock = None
|    | 479|+    global _master_keys_lock
|    | 480|+
|    | 481|+    terminate_ssh_clients()
|    | 482|+
|    | 483|+    for p in _master_processes:
|    | 484|+        try:
|    | 485|+            os.kill(p.pid, SIGTERM)
|    | 486|+            p.wait()
|    | 487|+        except OSError:
|    | 488|+            pass
|    | 489|+    del _master_processes[:]
|    | 490|+    _master_keys.clear()
|    | 491|+
|    | 492|+    d = ssh_sock(create=False)
|    | 493|+    if d:
|    | 494|+        try:
|    | 495|+            os.rmdir(os.path.dirname(d))
|    | 496|+        except OSError:
|    | 497|+            pass
|    | 498|+
|    | 499|+    # We're done with the lock, so we can delete it.
|    | 500|+    _master_keys_lock = None
| 501| 501| 
| 502| 502| URI_SCP = re.compile(r'^([^@:]*@?[^:/]{1,}):')
| 503| 503| URI_ALL = re.compile(r'^([a-z][a-z+-]*)://([^@/]*@?[^/]*)/')
[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
| 502| 502| URI_SCP = re.compile(r'^([^@:]*@?[^:/]{1,}):')
| 503| 503| URI_ALL = re.compile(r'^([a-z][a-z+-]*)://([^@/]*@?[^/]*)/')
| 504| 504| 
|    | 505|+
| 505| 506| def GetSchemeFromUrl(url):
| 506|    |-  m = URI_ALL.match(url)
| 507|    |-  if m:
| 508|    |-    return m.group(1)
| 509|    |-  return None
|    | 507|+    m = URI_ALL.match(url)
|    | 508|+    if m:
|    | 509|+        return m.group(1)
|    | 510|+    return None
|    | 511|+
| 510| 512| 
| 511| 513| @contextlib.contextmanager
| 512| 514| def GetUrlCookieFile(url, quiet):
[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
| 510| 510| 
| 511| 511| @contextlib.contextmanager
| 512| 512| def GetUrlCookieFile(url, quiet):
| 513|    |-  if url.startswith('persistent-'):
| 514|    |-    try:
| 515|    |-      p = subprocess.Popen(
| 516|    |-          ['git-remote-persistent-https', '-print_config', url],
| 517|    |-          stdin=subprocess.PIPE, stdout=subprocess.PIPE,
| 518|    |-          stderr=subprocess.PIPE)
| 519|    |-      try:
| 520|    |-        cookieprefix = 'http.cookiefile='
| 521|    |-        proxyprefix = 'http.proxy='
| 522|    |-        cookiefile = None
| 523|    |-        proxy = None
| 524|    |-        for line in p.stdout:
| 525|    |-          line = line.strip()
| 526|    |-          if line.startswith(cookieprefix):
| 527|    |-            cookiefile = line[len(cookieprefix):]
| 528|    |-          if line.startswith(proxyprefix):
| 529|    |-            proxy = line[len(proxyprefix):]
| 530|    |-        # Leave subprocess open, as cookie file may be transient.
| 531|    |-        if cookiefile or proxy:
| 532|    |-          yield cookiefile, proxy
| 533|    |-          return
| 534|    |-      finally:
| 535|    |-        p.stdin.close()
| 536|    |-        if p.wait():
| 537|    |-          err_msg = p.stderr.read()
| 538|    |-          if ' -print_config' in err_msg:
| 539|    |-            pass  # Persistent proxy doesn't support -print_config.
| 540|    |-          elif not quiet:
| 541|    |-            print(err_msg, file=sys.stderr)
| 542|    |-    except OSError as e:
| 543|    |-      if e.errno == errno.ENOENT:
| 544|    |-        pass  # No persistent proxy.
| 545|    |-      raise
| 546|    |-  yield GitConfig.ForUser().GetString('http.cookiefile'), None
|    | 513|+    if url.startswith('persistent-'):
|    | 514|+        try:
|    | 515|+            p = subprocess.Popen(
|    | 516|+                ['git-remote-persistent-https', '-print_config', url],
|    | 517|+                stdin=subprocess.PIPE, stdout=subprocess.PIPE,
|    | 518|+                stderr=subprocess.PIPE)
|    | 519|+            try:
|    | 520|+                cookieprefix = 'http.cookiefile='
|    | 521|+                proxyprefix = 'http.proxy='
|    | 522|+                cookiefile = None
|    | 523|+                proxy = None
|    | 524|+                for line in p.stdout:
|    | 525|+                    line = line.strip()
|    | 526|+                    if line.startswith(cookieprefix):
|    | 527|+                        cookiefile = line[len(cookieprefix):]
|    | 528|+                    if line.startswith(proxyprefix):
|    | 529|+                        proxy = line[len(proxyprefix):]
|    | 530|+                # Leave subprocess open, as cookie file may be transient.
|    | 531|+                if cookiefile or proxy:
|    | 532|+                    yield cookiefile, proxy
|    | 533|+                    return
|    | 534|+            finally:
|    | 535|+                p.stdin.close()
|    | 536|+                if p.wait():
|    | 537|+                    err_msg = p.stderr.read()
|    | 538|+                    if ' -print_config' in err_msg:
|    | 539|+                        pass  # Persistent proxy doesn't support -print_config.
|    | 540|+                    elif not quiet:
|    | 541|+                        print(err_msg, file=sys.stderr)
|    | 542|+        except OSError as e:
|    | 543|+            if e.errno == errno.ENOENT:
|    | 544|+                pass  # No persistent proxy.
|    | 545|+            raise
|    | 546|+    yield GitConfig.ForUser().GetString('http.cookiefile'), None
|    | 547|+
| 547| 548| 
| 548| 549| def _preconnect(url):
| 549| 550|   m = URI_ALL.match(url)
[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
| 546| 546|   yield GitConfig.ForUser().GetString('http.cookiefile'), None
| 547| 547| 
| 548| 548| def _preconnect(url):
| 549|    |-  m = URI_ALL.match(url)
| 550|    |-  if m:
| 551|    |-    scheme = m.group(1)
| 552|    |-    host = m.group(2)
| 553|    |-    if ':' in host:
| 554|    |-      host, port = host.split(':')
| 555|    |-    else:
| 556|    |-      port = None
| 557|    |-    if scheme in ('ssh', 'git+ssh', 'ssh+git'):
| 558|    |-      return _open_ssh(host, port)
|    | 549|+    m = URI_ALL.match(url)
|    | 550|+    if m:
|    | 551|+        scheme = m.group(1)
|    | 552|+        host = m.group(2)
|    | 553|+        if ':' in host:
|    | 554|+            host, port = host.split(':')
|    | 555|+        else:
|    | 556|+            port = None
|    | 557|+        if scheme in ('ssh', 'git+ssh', 'ssh+git'):
|    | 558|+            return _open_ssh(host, port)
|    | 559|+        return False
|    | 560|+
|    | 561|+    m = URI_SCP.match(url)
|    | 562|+    if m:
|    | 563|+        host = m.group(1)
|    | 564|+        return _open_ssh(host)
|    | 565|+
| 559| 566|     return False
| 560| 567| 
| 561| 568|   m = URI_SCP.match(url)
[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
| 558| 558|       return _open_ssh(host, port)
| 559| 559|     return False
| 560| 560| 
| 561|    |-  m = URI_SCP.match(url)
| 562|    |-  if m:
| 563|    |-    host = m.group(1)
| 564|    |-    return _open_ssh(host)
| 565|    |-
| 566|    |-  return False
| 567| 561| 
| 568| 562| class Remote(object):
| 569| 563|   """Configuration options related to a remote.

[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
| 566| 566|   return False
| 567| 567| 
| 568| 568| class Remote(object):
| 569|    |-  """Configuration options related to a remote.
| 570|    |-  """
| 571|    |-  def __init__(self, config, name):
| 572|    |-    self._config = config
| 573|    |-    self.name = name
| 574|    |-    self.url = self._Get('url')
| 575|    |-    self.pushUrl = self._Get('pushurl')
| 576|    |-    self.review = self._Get('review')
| 577|    |-    self.projectname = self._Get('projectname')
| 578|    |-    self.fetch = list(map(RefSpec.FromString,
| 579|    |-                      self._Get('fetch', all_keys=True)))
| 580|    |-    self._review_url = None
| 581|    |-
| 582|    |-  def _InsteadOf(self):
| 583|    |-    globCfg = GitConfig.ForUser()
| 584|    |-    urlList = globCfg.GetSubSections('url')
| 585|    |-    longest = ""
| 586|    |-    longestUrl = ""
| 587|    |-
| 588|    |-    for url in urlList:
| 589|    |-      key = "url." + url + ".insteadOf"
| 590|    |-      insteadOfList = globCfg.GetString(key, all_keys=True)
| 591|    |-
| 592|    |-      for insteadOf in insteadOfList:
| 593|    |-        if self.url.startswith(insteadOf) \
| 594|    |-        and len(insteadOf) > len(longest):
| 595|    |-          longest = insteadOf
| 596|    |-          longestUrl = url
| 597|    |-
| 598|    |-    if len(longest) == 0:
| 599|    |-      return self.url
| 600|    |-
| 601|    |-    return self.url.replace(longest, longestUrl, 1)
| 602|    |-
| 603|    |-  def PreConnectFetch(self):
| 604|    |-    connectionUrl = self._InsteadOf()
| 605|    |-    return _preconnect(connectionUrl)
| 606|    |-
| 607|    |-  def ReviewUrl(self, userEmail):
| 608|    |-    if self._review_url is None:
| 609|    |-      if self.review is None:
|    | 569|+    """Configuration options related to a remote.
|    | 570|+    """
|    | 571|+
|    | 572|+    def __init__(self, config, name):
|    | 573|+        self._config = config
|    | 574|+        self.name = name
|    | 575|+        self.url = self._Get('url')
|    | 576|+        self.pushUrl = self._Get('pushurl')
|    | 577|+        self.review = self._Get('review')
|    | 578|+        self.projectname = self._Get('projectname')
|    | 579|+        self.fetch = list(map(RefSpec.FromString,
|    | 580|+                              self._Get('fetch', all_keys=True)))
|    | 581|+        self._review_url = None
|    | 582|+
|    | 583|+    def _InsteadOf(self):
|    | 584|+        globCfg = GitConfig.ForUser()
|    | 585|+        urlList = globCfg.GetSubSections('url')
|    | 586|+        longest = ""
|    | 587|+        longestUrl = ""
|    | 588|+
|    | 589|+        for url in urlList:
|    | 590|+            key = "url." + url + ".insteadOf"
|    | 591|+            insteadOfList = globCfg.GetString(key, all_keys=True)
|    | 592|+
|    | 593|+            for insteadOf in insteadOfList:
|    | 594|+                if self.url.startswith(insteadOf) \
|    | 595|+                        and len(insteadOf) > len(longest):
|    | 596|+                    longest = insteadOf
|    | 597|+                    longestUrl = url
|    | 598|+
|    | 599|+        if len(longest) == 0:
|    | 600|+            return self.url
|    | 601|+
|    | 602|+        return self.url.replace(longest, longestUrl, 1)
|    | 603|+
|    | 604|+    def PreConnectFetch(self):
|    | 605|+        connectionUrl = self._InsteadOf()
|    | 606|+        return _preconnect(connectionUrl)
|    | 607|+
|    | 608|+    def ReviewUrl(self, userEmail):
|    | 609|+        if self._review_url is None:
|    | 610|+            if self.review is None:
|    | 611|+                return None
|    | 612|+
|    | 613|+            u = self.review
|    | 614|+            if u.startswith('persistent-'):
|    | 615|+                u = u[len('persistent-'):]
|    | 616|+            if u.split(':')[0] not in ('http', 'https', 'sso'):
|    | 617|+                u = 'http://%s' % u
|    | 618|+            if u.endswith('/Gerrit'):
|    | 619|+                u = u[:len(u) - len('/Gerrit')]
|    | 620|+            if u.endswith('/ssh_info'):
|    | 621|+                u = u[:len(u) - len('/ssh_info')]
|    | 622|+            if not u.endswith('/'):
|    | 623|+                u += '/'
|    | 624|+            http_url = u
|    | 625|+
|    | 626|+            if u in REVIEW_CACHE:
|    | 627|+                self._review_url = REVIEW_CACHE[u]
|    | 628|+            elif 'REPO_HOST_PORT_INFO' in os.environ:
|    | 629|+                host, port = os.environ['REPO_HOST_PORT_INFO'].split()
|    | 630|+                self._review_url = self._SshReviewUrl(userEmail, host, port)
|    | 631|+                REVIEW_CACHE[u] = self._review_url
|    | 632|+            elif u.startswith('sso:'):
|    | 633|+                self._review_url = u  # Assume it's right
|    | 634|+                REVIEW_CACHE[u] = self._review_url
|    | 635|+            else:
|    | 636|+                try:
|    | 637|+                    info_url = u + 'ssh_info'
|    | 638|+                    info = urllib.request.urlopen(info_url).read()
|    | 639|+                    if info == 'NOT_AVAILABLE' or '<' in info:
|    | 640|+                        # If `info` contains '<', we assume the server gave us some sort
|    | 641|+                        # of HTML response back, like maybe a login page.
|    | 642|+                        #
|    | 643|+                        # Assume HTTP if SSH is not enabled or ssh_info doesn't
|    | 644|+                        # look right.
|    | 645|+                        self._review_url = http_url
|    | 646|+                    else:
|    | 647|+                        host, port = info.split()
|    | 648|+                        self._review_url = self._SshReviewUrl(
|    | 649|+                            userEmail, host, port)
|    | 650|+                except urllib.error.HTTPError as e:
|    | 651|+                    raise UploadError('%s: %s' % (self.review, str(e)))
|    | 652|+                except urllib.error.URLError as e:
|    | 653|+                    raise UploadError('%s: %s' % (self.review, str(e)))
|    | 654|+                except HTTPException as e:
|    | 655|+                    raise UploadError('%s: %s' %
|    | 656|+                                      (self.review, e.__class__.__name__))
|    | 657|+
|    | 658|+                REVIEW_CACHE[u] = self._review_url
|    | 659|+        return self._review_url + self.projectname
|    | 660|+
|    | 661|+    def _SshReviewUrl(self, userEmail, host, port):
|    | 662|+        username = self._config.GetString('review.%s.username' % self.review)
|    | 663|+        if username is None:
|    | 664|+            username = userEmail.split('@')[0]
|    | 665|+        return 'ssh://%s@%s:%s/' % (username, host, port)
|    | 666|+
|    | 667|+    def ToLocal(self, rev):
|    | 668|+        """Convert a remote revision string to something we have locally.
|    | 669|+        """
|    | 670|+        if self.name == '.' or IsId(rev):
|    | 671|+            return rev
|    | 672|+
|    | 673|+        if not rev.startswith('refs/'):
|    | 674|+            rev = R_HEADS + rev
|    | 675|+
|    | 676|+        for spec in self.fetch:
|    | 677|+            if spec.SourceMatches(rev):
|    | 678|+                return spec.MapSource(rev)
|    | 679|+
|    | 680|+        if not rev.startswith(R_HEADS):
|    | 681|+            return rev
|    | 682|+
|    | 683|+        raise GitError('remote %s does not have %s' % (self.name, rev))
|    | 684|+
|    | 685|+    def WritesTo(self, ref):
|    | 686|+        """True if the remote stores to the tracking ref.
|    | 687|+        """
|    | 688|+        for spec in self.fetch:
|    | 689|+            if spec.DestMatches(ref):
|    | 690|+                return True
|    | 691|+        return False
|    | 692|+
|    | 693|+    def ResetFetch(self, mirror=False):
|    | 694|+        """Set the fetch refspec to its default value.
|    | 695|+        """
|    | 696|+        if mirror:
|    | 697|+            dst = 'refs/heads/*'
|    | 698|+        else:
|    | 699|+            dst = 'refs/remotes/%s/*' % self.name
|    | 700|+        self.fetch = [RefSpec(True, 'refs/heads/*', dst)]
|    | 701|+
|    | 702|+    def Save(self):
|    | 703|+        """Save this remote to the configuration.
|    | 704|+        """
|    | 705|+        self._Set('url', self.url)
|    | 706|+        if self.pushUrl is not None:
|    | 707|+            self._Set('pushurl', self.pushUrl + '/' + self.projectname)
|    | 708|+        else:
|    | 709|+            self._Set('pushurl', self.pushUrl)
|    | 710|+        self._Set('review', self.review)
|    | 711|+        self._Set('projectname', self.projectname)
|    | 712|+        self._Set('fetch', list(map(str, self.fetch)))
|    | 713|+
|    | 714|+    def _Set(self, key, value):
|    | 715|+        key = 'remote.%s.%s' % (self.name, key)
|    | 716|+        return self._config.SetString(key, value)
|    | 717|+
|    | 718|+    def _Get(self, key, all_keys=False):
|    | 719|+        key = 'remote.%s.%s' % (self.name, key)
|    | 720|+        return self._config.GetString(key, all_keys=all_keys)
|    | 721|+
|    | 722|+
|    | 723|+class Branch(object):
|    | 724|+    """Configuration options related to a single branch.
|    | 725|+    """
|    | 726|+
|    | 727|+    def __init__(self, config, name):
|    | 728|+        self._config = config
|    | 729|+        self.name = name
|    | 730|+        self.merge = self._Get('merge')
|    | 731|+
|    | 732|+        r = self._Get('remote')
|    | 733|+        if r:
|    | 734|+            self.remote = self._config.GetRemote(r)
|    | 735|+        else:
|    | 736|+            self.remote = None
|    | 737|+
|    | 738|+    @property
|    | 739|+    def LocalMerge(self):
|    | 740|+        """Convert the merge spec to a local name.
|    | 741|+        """
|    | 742|+        if self.remote and self.merge:
|    | 743|+            return self.remote.ToLocal(self.merge)
| 610| 744|         return None
| 611| 745| 
| 612| 746|       u = self.review
[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_config.py
|    |++++| /app/git_config.py
| 609| 609|       if self.review is None:
| 610| 610|         return None
| 611| 611| 
| 612|    |-      u = self.review
| 613|    |-      if u.startswith('persistent-'):
| 614|    |-        u = u[len('persistent-'):]
| 615|    |-      if u.split(':')[0] not in ('http', 'https', 'sso'):
| 616|    |-        u = 'http://%s' % u
| 617|    |-      if u.endswith('/Gerrit'):
| 618|    |-        u = u[:len(u) - len('/Gerrit')]
| 619|    |-      if u.endswith('/ssh_info'):
| 620|    |-        u = u[:len(u) - len('/ssh_info')]
| 621|    |-      if not u.endswith('/'):
| 622|    |-        u += '/'
| 623|    |-      http_url = u
| 624|    |-
| 625|    |-      if u in REVIEW_CACHE:
| 626|    |-        self._review_url = REVIEW_CACHE[u]
| 627|    |-      elif 'REPO_HOST_PORT_INFO' in os.environ:
| 628|    |-        host, port = os.environ['REPO_HOST_PORT_INFO'].split()
| 629|    |-        self._review_url = self._SshReviewUrl(userEmail, host, port)
| 630|    |-        REVIEW_CACHE[u] = self._review_url
| 631|    |-      elif u.startswith('sso:'):
| 632|    |-        self._review_url = u  # Assume it's right
| 633|    |-        REVIEW_CACHE[u] = self._review_url
| 634|    |-      else:
| 635|    |-        try:
| 636|    |-          info_url = u + 'ssh_info'
| 637|    |-          info = urllib.request.urlopen(info_url).read()
| 638|    |-          if info == 'NOT_AVAILABLE' or '<' in info:
| 639|    |-            # If `info` contains '<', we assume the server gave us some sort
| 640|    |-            # of HTML response back, like maybe a login page.
| 641|    |-            #
| 642|    |-            # Assume HTTP if SSH is not enabled or ssh_info doesn't look right.
| 643|    |-            self._review_url = http_url
| 644|    |-          else:
| 645|    |-            host, port = info.split()
| 646|    |-            self._review_url = self._SshReviewUrl(userEmail, host, port)
| 647|    |-        except urllib.error.HTTPError as e:
| 648|    |-          raise UploadError('%s: %s' % (self.review, str(e)))
| 649|    |-        except urllib.error.URLError as e:
| 650|    |-          raise UploadError('%s: %s' % (self.review, str(e)))
| 651|    |-        except HTTPException as e:
| 652|    |-          raise UploadError('%s: %s' % (self.review, e.__class__.__name__))
| 653|    |-
| 654|    |-        REVIEW_CACHE[u] = self._review_url
| 655|    |-    return self._review_url + self.projectname
| 656|    |-
| 657|    |-  def _SshReviewUrl(self, userEmail, host, port):
| 658|    |-    username = self._config.GetString('review.%s.username' % self.review)
| 659|    |-    if username is None:
| 660|    |-      username = userEmail.split('@')[0]
| 661|    |-    return 'ssh://%s@%s:%s/' % (username, host, port)
| 662|    |-
| 663|    |-  def ToLocal(self, rev):
| 664|    |-    """Convert a remote revision string to something we have locally.
| 665|    |-    """
| 666|    |-    if self.name == '.' or IsId(rev):
| 667|    |-      return rev
| 668|    |-
| 669|    |-    if not rev.startswith('refs/'):
| 670|    |-      rev = R_HEADS + rev
| 671|    |-
| 672|    |-    for spec in self.fetch:
| 673|    |-      if spec.SourceMatches(rev):
| 674|    |-        return spec.MapSource(rev)
| 675|    |-
| 676|    |-    if not rev.startswith(R_HEADS):
| 677|    |-      return rev
| 678|    |-
| 679|    |-    raise GitError('remote %s does not have %s' % (self.name, rev))
| 680|    |-
| 681|    |-  def WritesTo(self, ref):
| 682|    |-    """True if the remote stores to the tracking ref.
| 683|    |-    """
| 684|    |-    for spec in self.fetch:
| 685|    |-      if spec.DestMatches(ref):
| 686|    |-        return True
| 687|    |-    return False
| 688|    |-
| 689|    |-  def ResetFetch(self, mirror=False):
| 690|    |-    """Set the fetch refspec to its default value.
| 691|    |-    """
| 692|    |-    if mirror:
| 693|    |-      dst = 'refs/heads/*'
| 694|    |-    else:
| 695|    |-      dst = 'refs/remotes/%s/*' % self.name
| 696|    |-    self.fetch = [RefSpec(True, 'refs/heads/*', dst)]
| 697|    |-
| 698|    |-  def Save(self):
| 699|    |-    """Save this remote to the configuration.
| 700|    |-    """
| 701|    |-    self._Set('url', self.url)
| 702|    |-    if self.pushUrl is not None:
| 703|    |-      self._Set('pushurl', self.pushUrl + '/' + self.projectname)
| 704|    |-    else:
| 705|    |-      self._Set('pushurl', self.pushUrl)
| 706|    |-    self._Set('review', self.review)
| 707|    |-    self._Set('projectname', self.projectname)
| 708|    |-    self._Set('fetch', list(map(str, self.fetch)))
| 709|    |-
| 710|    |-  def _Set(self, key, value):
| 711|    |-    key = 'remote.%s.%s' % (self.name, key)
| 712|    |-    return self._config.SetString(key, value)
| 713|    |-
| 714|    |-  def _Get(self, key, all_keys=False):
| 715|    |-    key = 'remote.%s.%s' % (self.name, key)
| 716|    |-    return self._config.GetString(key, all_keys = all_keys)
| 717|    |-
| 718|    |-
| 719|    |-class Branch(object):
| 720|    |-  """Configuration options related to a single branch.
| 721|    |-  """
| 722|    |-  def __init__(self, config, name):
| 723|    |-    self._config = config
| 724|    |-    self.name = name
| 725|    |-    self.merge = self._Get('merge')
| 726|    |-
| 727|    |-    r = self._Get('remote')
| 728|    |-    if r:
| 729|    |-      self.remote = self._config.GetRemote(r)
| 730|    |-    else:
| 731|    |-      self.remote = None
| 732|    |-
| 733|    |-  @property
| 734|    |-  def LocalMerge(self):
| 735|    |-    """Convert the merge spec to a local name.
| 736|    |-    """
| 737|    |-    if self.remote and self.merge:
| 738|    |-      return self.remote.ToLocal(self.merge)
| 739|    |-    return None
| 740|    |-
| 741|    |-  def Save(self):
| 742|    |-    """Save this branch back into the configuration.
| 743|    |-    """
| 744|    |-    if self._config.HasSection('branch', self.name):
| 745|    |-      if self.remote:
| 746|    |-        self._Set('remote', self.remote.name)
| 747|    |-      else:
| 748|    |-        self._Set('remote', None)
| 749|    |-      self._Set('merge', self.merge)
| 750|    |-
| 751|    |-    else:
| 752|    |-      fd = open(self._config.file, 'a')
| 753|    |-      try:
| 754|    |-        fd.write('[branch "%s"]\n' % self.name)
| 755|    |-        if self.remote:
| 756|    |-          fd.write('\tremote = %s\n' % self.remote.name)
| 757|    |-        if self.merge:
| 758|    |-          fd.write('\tmerge = %s\n' % self.merge)
| 759|    |-      finally:
| 760|    |-        fd.close()
| 761|    |-
| 762|    |-  def _Set(self, key, value):
| 763|    |-    key = 'branch.%s.%s' % (self.name, key)
| 764|    |-    return self._config.SetString(key, value)
| 765|    |-
| 766|    |-  def _Get(self, key, all_keys=False):
| 767|    |-    key = 'branch.%s.%s' % (self.name, key)
| 768|    |-    return self._config.GetString(key, all_keys = all_keys)
|    | 612|+    def Save(self):
|    | 613|+        """Save this branch back into the configuration.
|    | 614|+        """
|    | 615|+        if self._config.HasSection('branch', self.name):
|    | 616|+            if self.remote:
|    | 617|+                self._Set('remote', self.remote.name)
|    | 618|+            else:
|    | 619|+                self._Set('remote', None)
|    | 620|+            self._Set('merge', self.merge)
|    | 621|+
|    | 622|+        else:
|    | 623|+            fd = open(self._config.file, 'a')
|    | 624|+            try:
|    | 625|+                fd.write('[branch "%s"]\n' % self.name)
|    | 626|+                if self.remote:
|    | 627|+                    fd.write('\tremote = %s\n' % self.remote.name)
|    | 628|+                if self.merge:
|    | 629|+                    fd.write('\tmerge = %s\n' % self.merge)
|    | 630|+            finally:
|    | 631|+                fd.close()
|    | 632|+
|    | 633|+    def _Set(self, key, value):
|    | 634|+        key = 'branch.%s.%s' % (self.name, key)
|    | 635|+        return self._config.SetString(key, value)
|    | 636|+
|    | 637|+    def _Get(self, key, all_keys=False):
|    | 638|+        key = 'branch.%s.%s' % (self.name, key)
|    | 639|+        return self._config.GetString(key, all_keys=all_keys)
[INFO][02:00:49] Applied 'ShowPatchAction' on 'git_config.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/diffmanifests.py
|    |++++| /app/subcmds/diffmanifests.py
|  17|  17| from command import PagedCommand
|  18|  18| from manifest_xml import XmlManifest
|  19|  19| 
|    |  20|+
|  20|  21| class _Coloring(Coloring):
|  21|    |-  def __init__(self, config):
|  22|    |-    Coloring.__init__(self, config, "status")
|    |  22|+
|    |  23|+    def __init__(self, config):
|    |  24|+        Coloring.__init__(self, config, "status")
|    |  25|+
|  23|  26| 
|  24|  27| class Diffmanifests(PagedCommand):
|  25|  28|   """ A command to see logs in projects represented by manifests
[INFO][02:00:49] Applied 'ShowPatchAction' on 'subcmds/diffmanifests.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/diffmanifests.py
|    |++++| /app/subcmds/diffmanifests.py
|  22|  22|     Coloring.__init__(self, config, "status")
|  23|  23| 
|  24|  24| class Diffmanifests(PagedCommand):
|  25|    |-  """ A command to see logs in projects represented by manifests
|  26|    |-
|  27|    |-  This is used to see deeper differences between manifests. Where a simple
|  28|    |-  diff would only show a diff of sha1s for example, this command will display
|  29|    |-  the logs of the project between both sha1s, allowing user to see diff at a
|  30|    |-  deeper level.
|  31|    |-  """
|  32|    |-
|  33|    |-  common = True
|  34|    |-  helpSummary = "Manifest diff utility"
|  35|    |-  helpUsage = """%prog manifest1.xml [manifest2.xml] [options]"""
|  36|    |-
|  37|    |-  helpDescription = """
|    |  25|+    """ A command to see logs in projects represented by manifests
|    |  26|+
|    |  27|+    This is used to see deeper differences between manifests. Where a simple
|    |  28|+    diff would only show a diff of sha1s for example, this command will display
|    |  29|+    the logs of the project between both sha1s, allowing user to see diff at a
|    |  30|+    deeper level.
|    |  31|+    """
|    |  32|+
|    |  33|+    common = True
|    |  34|+    helpSummary = "Manifest diff utility"
|    |  35|+    helpUsage = """%prog manifest1.xml [manifest2.xml] [options]"""
|    |  36|+
|    |  37|+    helpDescription = """
|  38|  38| The %prog command shows differences between project revisions of manifest1 and
|  39|  39| manifest2. if manifest2 is not specified, current manifest.xml will be used
|  40|  40| instead. Both absolute and relative paths may be used for manifests. Relative

[INFO][02:00:49] Applied 'ShowPatchAction' on 'subcmds/diffmanifests.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/diffmanifests.py
|    |++++| /app/subcmds/diffmanifests.py
|  64|  64| 
|  65|  65| """
|  66|  66| 
|  67|    |-  def _Options(self, p):
|  68|    |-    p.add_option('--raw',
|  69|    |-                 dest='raw', action='store_true',
|  70|    |-                 help='Display raw diff.')
|  71|    |-    p.add_option('--no-color',
|  72|    |-                 dest='color', action='store_false', default=True,
|  73|    |-                 help='does not display the diff in color.')
|  74|    |-    p.add_option('--pretty-format',
|  75|    |-                 dest='pretty_format', action='store',
|  76|    |-                 metavar='<FORMAT>',
|  77|    |-                 help='print the log using a custom git pretty format string')
|  78|    |-
|  79|    |-  def _printRawDiff(self, diff):
|  80|    |-    for project in diff['added']:
|  81|    |-      self.printText("A %s %s" % (project.relpath, project.revisionExpr))
|  82|    |-      self.out.nl()
|  83|    |-
|  84|    |-    for project in diff['removed']:
|  85|    |-      self.printText("R %s %s" % (project.relpath, project.revisionExpr))
|  86|    |-      self.out.nl()
|  87|    |-
|  88|    |-    for project, otherProject in diff['changed']:
|  89|    |-      self.printText("C %s %s %s" % (project.relpath, project.revisionExpr,
|  90|    |-                                     otherProject.revisionExpr))
|  91|    |-      self.out.nl()
|  92|    |-      self._printLogs(project, otherProject, raw=True, color=False)
|  93|    |-
|  94|    |-    for project, otherProject in diff['unreachable']:
|  95|    |-      self.printText("U %s %s %s" % (project.relpath, project.revisionExpr,
|  96|    |-                                     otherProject.revisionExpr))
|  97|    |-      self.out.nl()
|  98|    |-
|  99|    |-  def _printDiff(self, diff, color=True, pretty_format=None):
| 100|    |-    if diff['added']:
| 101|    |-      self.out.nl()
| 102|    |-      self.printText('added projects : \n')
| 103|    |-      self.out.nl()
| 104|    |-      for project in diff['added']:
| 105|    |-        self.printProject('\t%s' % (project.relpath))
| 106|    |-        self.printText(' at revision ')
| 107|    |-        self.printRevision(project.revisionExpr)
| 108|    |-        self.out.nl()
| 109|    |-
| 110|    |-    if diff['removed']:
| 111|    |-      self.out.nl()
| 112|    |-      self.printText('removed projects : \n')
| 113|    |-      self.out.nl()
| 114|    |-      for project in diff['removed']:
| 115|    |-        self.printProject('\t%s' % (project.relpath))
| 116|    |-        self.printText(' at revision ')
| 117|    |-        self.printRevision(project.revisionExpr)
| 118|    |-        self.out.nl()
| 119|    |-
| 120|    |-    if diff['changed']:
| 121|    |-      self.out.nl()
| 122|    |-      self.printText('changed projects : \n')
| 123|    |-      self.out.nl()
| 124|    |-      for project, otherProject in diff['changed']:
| 125|    |-        self.printProject('\t%s' % (project.relpath))
| 126|    |-        self.printText(' changed from ')
| 127|    |-        self.printRevision(project.revisionExpr)
| 128|    |-        self.printText(' to ')
| 129|    |-        self.printRevision(otherProject.revisionExpr)
| 130|    |-        self.out.nl()
| 131|    |-        self._printLogs(project, otherProject, raw=False, color=color,
| 132|    |-                        pretty_format=pretty_format)
| 133|    |-        self.out.nl()
| 134|    |-
| 135|    |-    if diff['unreachable']:
| 136|    |-      self.out.nl()
| 137|    |-      self.printText('projects with unreachable revisions : \n')
| 138|    |-      self.out.nl()
| 139|    |-      for project, otherProject in diff['unreachable']:
| 140|    |-        self.printProject('\t%s ' % (project.relpath))
| 141|    |-        self.printRevision(project.revisionExpr)
| 142|    |-        self.printText(' or ')
| 143|    |-        self.printRevision(otherProject.revisionExpr)
| 144|    |-        self.printText(' not found')
| 145|    |-        self.out.nl()
| 146|    |-
| 147|    |-  def _printLogs(self, project, otherProject, raw=False, color=True,
| 148|    |-                 pretty_format=None):
| 149|    |-
| 150|    |-    logs = project.getAddedAndRemovedLogs(otherProject,
| 151|    |-                                          oneline=(pretty_format is None),
| 152|    |-                                          color=color,
| 153|    |-                                          pretty_format=pretty_format)
| 154|    |-    if logs['removed']:
| 155|    |-      removedLogs = logs['removed'].split('\n')
| 156|    |-      for log in removedLogs:
| 157|    |-        if log.strip():
| 158|    |-          if raw:
| 159|    |-            self.printText(' R ' + log)
| 160|    |-            self.out.nl()
| 161|    |-          else:
| 162|    |-            self.printRemoved('\t\t[-] ')
| 163|    |-            self.printText(log)
| 164|    |-            self.out.nl()
| 165|    |-
| 166|    |-    if logs['added']:
| 167|    |-      addedLogs = logs['added'].split('\n')
| 168|    |-      for log in addedLogs:
| 169|    |-        if log.strip():
| 170|    |-          if raw:
| 171|    |-            self.printText(' A ' + log)
| 172|    |-            self.out.nl()
| 173|    |-          else:
| 174|    |-            self.printAdded('\t\t[+] ')
| 175|    |-            self.printText(log)
| 176|    |-            self.out.nl()
| 177|    |-
| 178|    |-  def Execute(self, opt, args):
| 179|    |-    if not args or len(args) > 2:
| 180|    |-      self.Usage()
| 181|    |-
| 182|    |-    self.out = _Coloring(self.manifest.globalConfig)
| 183|    |-    self.printText = self.out.nofmt_printer('text')
| 184|    |-    if opt.color:
| 185|    |-      self.printProject = self.out.nofmt_printer('project', attr = 'bold')
| 186|    |-      self.printAdded = self.out.nofmt_printer('green', fg = 'green', attr = 'bold')
| 187|    |-      self.printRemoved = self.out.nofmt_printer('red', fg = 'red', attr = 'bold')
| 188|    |-      self.printRevision = self.out.nofmt_printer('revision', fg = 'yellow')
| 189|    |-    else:
| 190|    |-      self.printProject = self.printAdded = self.printRemoved = self.printRevision = self.printText
| 191|    |-
| 192|    |-    manifest1 = XmlManifest(self.manifest.repodir)
| 193|    |-    manifest1.Override(args[0])
| 194|    |-    if len(args) == 1:
| 195|    |-      manifest2 = self.manifest
| 196|    |-    else:
| 197|    |-      manifest2 = XmlManifest(self.manifest.repodir)
| 198|    |-      manifest2.Override(args[1])
| 199|    |-
| 200|    |-    diff = manifest1.projectsDiff(manifest2)
| 201|    |-    if opt.raw:
| 202|    |-      self._printRawDiff(diff)
| 203|    |-    else:
| 204|    |-      self._printDiff(diff, color=opt.color, pretty_format=opt.pretty_format)
|    |  67|+    def _Options(self, p):
|    |  68|+        p.add_option('--raw',
|    |  69|+                     dest='raw', action='store_true',
|    |  70|+                     help='Display raw diff.')
|    |  71|+        p.add_option('--no-color',
|    |  72|+                     dest='color', action='store_false', default=True,
|    |  73|+                     help='does not display the diff in color.')
|    |  74|+        p.add_option('--pretty-format',
|    |  75|+                     dest='pretty_format', action='store',
|    |  76|+                     metavar='<FORMAT>',
|    |  77|+                     help='print the log using a custom git pretty format string')
|    |  78|+
|    |  79|+    def _printRawDiff(self, diff):
|    |  80|+        for project in diff['added']:
|    |  81|+            self.printText("A %s %s" % (project.relpath, project.revisionExpr))
|    |  82|+            self.out.nl()
|    |  83|+
|    |  84|+        for project in diff['removed']:
|    |  85|+            self.printText("R %s %s" % (project.relpath, project.revisionExpr))
|    |  86|+            self.out.nl()
|    |  87|+
|    |  88|+        for project, otherProject in diff['changed']:
|    |  89|+            self.printText("C %s %s %s" % (project.relpath, project.revisionExpr,
|    |  90|+                                           otherProject.revisionExpr))
|    |  91|+            self.out.nl()
|    |  92|+            self._printLogs(project, otherProject, raw=True, color=False)
|    |  93|+
|    |  94|+        for project, otherProject in diff['unreachable']:
|    |  95|+            self.printText("U %s %s %s" % (project.relpath, project.revisionExpr,
|    |  96|+                                           otherProject.revisionExpr))
|    |  97|+            self.out.nl()
|    |  98|+
|    |  99|+    def _printDiff(self, diff, color=True, pretty_format=None):
|    | 100|+        if diff['added']:
|    | 101|+            self.out.nl()
|    | 102|+            self.printText('added projects : \n')
|    | 103|+            self.out.nl()
|    | 104|+            for project in diff['added']:
|    | 105|+                self.printProject('\t%s' % (project.relpath))
|    | 106|+                self.printText(' at revision ')
|    | 107|+                self.printRevision(project.revisionExpr)
|    | 108|+                self.out.nl()
|    | 109|+
|    | 110|+        if diff['removed']:
|    | 111|+            self.out.nl()
|    | 112|+            self.printText('removed projects : \n')
|    | 113|+            self.out.nl()
|    | 114|+            for project in diff['removed']:
|    | 115|+                self.printProject('\t%s' % (project.relpath))
|    | 116|+                self.printText(' at revision ')
|    | 117|+                self.printRevision(project.revisionExpr)
|    | 118|+                self.out.nl()
|    | 119|+
|    | 120|+        if diff['changed']:
|    | 121|+            self.out.nl()
|    | 122|+            self.printText('changed projects : \n')
|    | 123|+            self.out.nl()
|    | 124|+            for project, otherProject in diff['changed']:
|    | 125|+                self.printProject('\t%s' % (project.relpath))
|    | 126|+                self.printText(' changed from ')
|    | 127|+                self.printRevision(project.revisionExpr)
|    | 128|+                self.printText(' to ')
|    | 129|+                self.printRevision(otherProject.revisionExpr)
|    | 130|+                self.out.nl()
|    | 131|+                self._printLogs(project, otherProject, raw=False, color=color,
|    | 132|+                                pretty_format=pretty_format)
|    | 133|+                self.out.nl()
|    | 134|+
|    | 135|+        if diff['unreachable']:
|    | 136|+            self.out.nl()
|    | 137|+            self.printText('projects with unreachable revisions : \n')
|    | 138|+            self.out.nl()
|    | 139|+            for project, otherProject in diff['unreachable']:
|    | 140|+                self.printProject('\t%s ' % (project.relpath))
|    | 141|+                self.printRevision(project.revisionExpr)
|    | 142|+                self.printText(' or ')
|    | 143|+                self.printRevision(otherProject.revisionExpr)
|    | 144|+                self.printText(' not found')
|    | 145|+                self.out.nl()
|    | 146|+
|    | 147|+    def _printLogs(self, project, otherProject, raw=False, color=True,
|    | 148|+                   pretty_format=None):
|    | 149|+
|    | 150|+        logs = project.getAddedAndRemovedLogs(otherProject,
|    | 151|+                                              oneline=(pretty_format is None),
|    | 152|+                                              color=color,
|    | 153|+                                              pretty_format=pretty_format)
|    | 154|+        if logs['removed']:
|    | 155|+            removedLogs = logs['removed'].split('\n')
|    | 156|+            for log in removedLogs:
|    | 157|+                if log.strip():
|    | 158|+                    if raw:
|    | 159|+                        self.printText(' R ' + log)
|    | 160|+                        self.out.nl()
|    | 161|+                    else:
|    | 162|+                        self.printRemoved('\t\t[-] ')
|    | 163|+                        self.printText(log)
|    | 164|+                        self.out.nl()
|    | 165|+
|    | 166|+        if logs['added']:
|    | 167|+            addedLogs = logs['added'].split('\n')
|    | 168|+            for log in addedLogs:
|    | 169|+                if log.strip():
|    | 170|+                    if raw:
|    | 171|+                        self.printText(' A ' + log)
|    | 172|+                        self.out.nl()
|    | 173|+                    else:
|    | 174|+                        self.printAdded('\t\t[+] ')
|    | 175|+                        self.printText(log)
|    | 176|+                        self.out.nl()
|    | 177|+
|    | 178|+    def Execute(self, opt, args):
|    | 179|+        if not args or len(args) > 2:
|    | 180|+            self.Usage()
|    | 181|+
|    | 182|+        self.out = _Coloring(self.manifest.globalConfig)
|    | 183|+        self.printText = self.out.nofmt_printer('text')
|    | 184|+        if opt.color:
|    | 185|+            self.printProject = self.out.nofmt_printer('project', attr='bold')
|    | 186|+            self.printAdded = self.out.nofmt_printer(
|    | 187|+                'green', fg='green', attr='bold')
|    | 188|+            self.printRemoved = self.out.nofmt_printer(
|    | 189|+                'red', fg='red', attr='bold')
|    | 190|+            self.printRevision = self.out.nofmt_printer(
|    | 191|+                'revision', fg='yellow')
|    | 192|+        else:
|    | 193|+            self.printProject = self.printAdded = self.printRemoved = self.printRevision = self.printText
|    | 194|+
|    | 195|+        manifest1 = XmlManifest(self.manifest.repodir)
|    | 196|+        manifest1.Override(args[0])
|    | 197|+        if len(args) == 1:
|    | 198|+            manifest2 = self.manifest
|    | 199|+        else:
|    | 200|+            manifest2 = XmlManifest(self.manifest.repodir)
|    | 201|+            manifest2.Override(args[1])
|    | 202|+
|    | 203|+        diff = manifest1.projectsDiff(manifest2)
|    | 204|+        if opt.raw:
|    | 205|+            self._printRawDiff(diff)
|    | 206|+        else:
|    | 207|+            self._printDiff(diff, color=opt.color,
|    | 208|+                            pretty_format=opt.pretty_format)
[INFO][02:00:49] Applied 'ShowPatchAction' on 'subcmds/diffmanifests.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/progress.py
|    |++++| /app/progress.py
|  20|  20| 
|  21|  21| _NOT_TTY = not os.isatty(2)
|  22|  22| 
|    |  23|+
|  23|  24| class Progress(object):
|  24|    |-  def __init__(self, title, total=0, units=''):
|  25|    |-    self._title = title
|  26|    |-    self._total = total
|  27|    |-    self._done = 0
|  28|    |-    self._lastp = -1
|  29|    |-    self._start = time()
|  30|    |-    self._show = False
|  31|    |-    self._units = units
|  32|  25| 
|  33|    |-  def update(self, inc=1):
|  34|    |-    self._done += inc
|    |  26|+    def __init__(self, title, total=0, units=''):
|    |  27|+        self._title = title
|    |  28|+        self._total = total
|    |  29|+        self._done = 0
|    |  30|+        self._lastp = -1
|    |  31|+        self._start = time()
|    |  32|+        self._show = False
|    |  33|+        self._units = units
|  35|  34| 
|  36|    |-    if _NOT_TTY or IsTrace():
|  37|    |-      return
|    |  35|+    def update(self, inc=1):
|    |  36|+        self._done += inc
|  38|  37| 
|  39|    |-    if not self._show:
|  40|    |-      if 0.5 <= time() - self._start:
|  41|    |-        self._show = True
|  42|    |-      else:
|  43|    |-        return
|    |  38|+        if _NOT_TTY or IsTrace():
|    |  39|+            return
|  44|  40| 
|  45|    |-    if self._total <= 0:
|  46|    |-      sys.stderr.write('\r%s: %d, ' % (
|  47|    |-        self._title,
|  48|    |-        self._done))
|  49|    |-      sys.stderr.flush()
|  50|    |-    else:
|  51|    |-      p = (100 * self._done) / self._total
|    |  41|+        if not self._show:
|    |  42|+            if 0.5 <= time() - self._start:
|    |  43|+                self._show = True
|    |  44|+            else:
|    |  45|+                return
|  52|  46| 
|  53|    |-      if self._lastp != p:
|  54|    |-        self._lastp = p
|  55|    |-        sys.stderr.write('\r%s: %3d%% (%d%s/%d%s)  ' % (
|  56|    |-          self._title,
|  57|    |-          p,
|  58|    |-          self._done, self._units,
|  59|    |-          self._total, self._units))
|  60|    |-        sys.stderr.flush()
|    |  47|+        if self._total <= 0:
|    |  48|+            sys.stderr.write('\r%s: %d, ' % (
|    |  49|+              self._title,
|    |  50|+              self._done))
|    |  51|+            sys.stderr.flush()
|    |  52|+        else:
|    |  53|+            p = (100 * self._done) / self._total
|  61|  54| 
|  62|    |-  def end(self):
|  63|    |-    if _NOT_TTY or IsTrace() or not self._show:
|  64|    |-      return
|    |  55|+            if self._lastp != p:
|    |  56|+                self._lastp = p
|    |  57|+                sys.stderr.write('\r%s: %3d%% (%d%s/%d%s)  ' % (
|    |  58|+                  self._title,
|    |  59|+                  p,
|    |  60|+                  self._done, self._units,
|    |  61|+                  self._total, self._units))
|    |  62|+                sys.stderr.flush()
|  65|  63| 
|  66|    |-    if self._total <= 0:
|  67|    |-      sys.stderr.write('\r%s: %d, done.  \n' % (
|  68|    |-        self._title,
|  69|    |-        self._done))
|  70|    |-      sys.stderr.flush()
|  71|    |-    else:
|  72|    |-      p = (100 * self._done) / self._total
|  73|    |-      sys.stderr.write('\r%s: %3d%% (%d%s/%d%s), done.  \n' % (
|  74|    |-        self._title,
|  75|    |-        p,
|  76|    |-        self._done, self._units,
|  77|    |-        self._total, self._units))
|  78|    |-      sys.stderr.flush()
|    |  64|+    def end(self):
|    |  65|+        if _NOT_TTY or IsTrace() or not self._show:
|    |  66|+            return
|    |  67|+
|    |  68|+        if self._total <= 0:
|    |  69|+            sys.stderr.write('\r%s: %d, done.  \n' % (
|    |  70|+              self._title,
|    |  71|+              self._done))
|    |  72|+            sys.stderr.flush()
|    |  73|+        else:
|    |  74|+            p = (100 * self._done) / self._total
|    |  75|+            sys.stderr.write('\r%s: %3d%% (%d%s/%d%s), done.  \n' % (
|    |  76|+              self._title,
|    |  77|+              p,
|    |  78|+              self._done, self._units,
|    |  79|+              self._total, self._units))
|    |  80|+            sys.stderr.flush()
[INFO][02:00:49] Applied 'ShowPatchAction' on 'progress.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
|  28|  28| 
|  29|  29| from pyversion import is_python3
|  30|  30| if is_python3():
|  31|    |-  import http.cookiejar as cookielib
|  32|    |-  import urllib.error
|  33|    |-  import urllib.parse
|  34|    |-  import urllib.request
|  35|    |-  import xmlrpc.client
|    |  31|+    import http.cookiejar as cookielib
|    |  32|+    import urllib.error
|    |  33|+    import urllib.parse
|    |  34|+    import urllib.request
|    |  35|+    import xmlrpc.client
|  36|  36| else:
|  37|    |-  import cookielib
|  38|    |-  import imp
|  39|    |-  import urllib2
|  40|    |-  import urlparse
|  41|    |-  import xmlrpclib
|  42|    |-  urllib = imp.new_module('urllib')
|  43|    |-  urllib.error = urllib2
|  44|    |-  urllib.parse = urlparse
|  45|    |-  urllib.request = urllib2
|  46|    |-  xmlrpc = imp.new_module('xmlrpc')
|  47|    |-  xmlrpc.client = xmlrpclib
|    |  37|+    import cookielib
|    |  38|+    import imp
|    |  39|+    import urllib2
|    |  40|+    import urlparse
|    |  41|+    import xmlrpclib
|    |  42|+    urllib = imp.new_module('urllib')
|    |  43|+    urllib.error = urllib2
|    |  44|+    urllib.parse = urlparse
|    |  45|+    urllib.request = urllib2
|    |  46|+    xmlrpc = imp.new_module('xmlrpc')
|    |  47|+    xmlrpc.client = xmlrpclib
|  48|  48| 
|  49|  49| try:
|  50|  50|   import threading as _threading
[INFO][02:00:51] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
|  47|  47|   xmlrpc.client = xmlrpclib
|  48|  48| 
|  49|  49| try:
|  50|    |-  import threading as _threading
|    |  50|+    import threading as _threading
|  51|  51| except ImportError:
|  52|    |-  import dummy_threading as _threading
|    |  52|+    import dummy_threading as _threading
|  53|  53| 
|  54|  54| try:
|  55|  55|   import resource
[INFO][02:00:51] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
|  52|  52|   import dummy_threading as _threading
|  53|  53| 
|  54|  54| try:
|  55|    |-  import resource
|  56|    |-  def _rlimit_nofile():
|  57|    |-    return resource.getrlimit(resource.RLIMIT_NOFILE)
|    |  55|+    import resource
|    |  56|+
|    |  57|+    def _rlimit_nofile():
|    |  58|+        return resource.getrlimit(resource.RLIMIT_NOFILE)
|  58|  59| except ImportError:
|  59|    |-  def _rlimit_nofile():
|  60|    |-    return (256, 256)
|    |  60|+    def _rlimit_nofile():
|    |  61|+        return (256, 256)
|  61|  62| 
|  62|  63| try:
|  63|  64|   import multiprocessing

[INFO][02:00:51] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
|  60|  60|     return (256, 256)
|  61|  61| 
|  62|  62| try:
|  63|    |-  import multiprocessing
|    |  63|+    import multiprocessing
|  64|  64| except ImportError:
|  65|    |-  multiprocessing = None
|    |  65|+    multiprocessing = None
|  66|  66| 
|  67|  67| from git_command import GIT, git_require
[INFO][02:00:51] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.|  68|  68| from git_config import GetUrlCookieFile
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
|  79|  79| 
|  80|  80| _ONE_DAY_S = 24 * 60 * 60
|  81|  81| 
|    |  82|+
|  82|  83| class _FetchError(Exception):
|  83|    |-  """Internal error thrown in _FetchHelper() when we don't want stack trace."""
|  84|    |-  pass
|    |  84|+    """Internal error thrown in _FetchHelper() when we don't want stack trace."""
|    |  85|+    pass
|    |  86|+
|  85|  87| 
|  86|  88| class Sync(Command, MirrorSafeCommand):
|  87|  89|   jobs = 1

[INFO][02:00:51] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
|  84|  84|   pass
|  85|  85| 
|  86|  86| class Sync(Command, MirrorSafeCommand):
|  87|    |-  jobs = 1
|  88|    |-  common = True
|  89|    |-  helpSummary = "Update working tree to the latest revision"
|  90|    |-  helpUsage = """
|    |  87|+    jobs = 1
|    |  88|+    common = True
|    |  89|+    helpSummary = "Update working tree to the latest revision"
|    |  90|+    helpUsage = """
|  91|  91| %prog [<project>...]
|  92|  92| """
|  93|  93|   helpDescription = """
[INFO][02:00:51] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
|  90|  90|   helpUsage = """
|  91|  91| %prog [<project>...]
|  92|  92| """
|  93|    |-  helpDescription = """
|    |  93|+    helpDescription = """
|  94|  94| The '%prog' command synchronizes local project directories
|  95|  95| with the remote repositories specified in the manifest.  If a local
|  96|  96| project does not yet exist, it will clone a new local directory from

[INFO][02:00:51] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
| 184| 184| 
| 185| 185| """
| 186| 186| 
| 187|    |-  def _Options(self, p, show_smart=True):
| 188|    |-    try:
| 189|    |-      self.jobs = self.manifest.default.sync_j
| 190|    |-    except ManifestParseError:
| 191|    |-      self.jobs = 1
| 192|    |-
| 193|    |-    p.add_option('-f', '--force-broken',
| 194|    |-                 dest='force_broken', action='store_true',
| 195|    |-                 help="continue sync even if a project fails to sync")
| 196|    |-    p.add_option('--force-sync',
| 197|    |-                 dest='force_sync', action='store_true',
| 198|    |-                 help="overwrite an existing git directory if it needs to "
| 199|    |-                      "point to a different object directory. WARNING: this "
| 200|    |-                      "may cause loss of data")
| 201|    |-    p.add_option('-l', '--local-only',
| 202|    |-                 dest='local_only', action='store_true',
| 203|    |-                 help="only update working tree, don't fetch")
| 204|    |-    p.add_option('-n', '--network-only',
| 205|    |-                 dest='network_only', action='store_true',
| 206|    |-                 help="fetch only, don't update working tree")
| 207|    |-    p.add_option('-d', '--detach',
| 208|    |-                 dest='detach_head', action='store_true',
| 209|    |-                 help='detach projects back to manifest revision')
| 210|    |-    p.add_option('-c', '--current-branch',
| 211|    |-                 dest='current_branch_only', action='store_true',
| 212|    |-                 help='fetch only current branch from server')
| 213|    |-    p.add_option('-q', '--quiet',
| 214|    |-                 dest='quiet', action='store_true',
| 215|    |-                 help='be more quiet')
| 216|    |-    p.add_option('-j', '--jobs',
| 217|    |-                 dest='jobs', action='store', type='int',
| 218|    |-                 help="projects to fetch simultaneously (default %d)" % self.jobs)
| 219|    |-    p.add_option('-m', '--manifest-name',
| 220|    |-                 dest='manifest_name',
| 221|    |-                 help='temporary manifest to use for this sync', metavar='NAME.xml')
| 222|    |-    p.add_option('--no-clone-bundle',
| 223|    |-                 dest='no_clone_bundle', action='store_true',
| 224|    |-                 help='disable use of /clone.bundle on HTTP/HTTPS')
| 225|    |-    p.add_option('-u', '--manifest-server-username', action='store',
| 226|    |-                 dest='manifest_server_username',
| 227|    |-                 help='username to authenticate with the manifest server')
| 228|    |-    p.add_option('-p', '--manifest-server-password', action='store',
| 229|    |-                 dest='manifest_server_password',
| 230|    |-                 help='password to authenticate with the manifest server')
| 231|    |-    p.add_option('--fetch-submodules',
| 232|    |-                 dest='fetch_submodules', action='store_true',
| 233|    |-                 help='fetch submodules from server')
| 234|    |-    p.add_option('--no-tags',
| 235|    |-                 dest='no_tags', action='store_true',
| 236|    |-                 help="don't fetch tags")
| 237|    |-    p.add_option('--optimized-fetch',
| 238|    |-                 dest='optimized_fetch', action='store_true',
| 239|    |-                 help='only fetch projects fixed to sha1 if revision does not exist locally')
| 240|    |-    p.add_option('--prune', dest='prune', action='store_true',
| 241|    |-                 help='delete refs that no longer exist on the remote')
| 242|    |-    if show_smart:
| 243|    |-      p.add_option('-s', '--smart-sync',
| 244|    |-                   dest='smart_sync', action='store_true',
| 245|    |-                   help='smart sync using manifest from the latest known good build')
| 246|    |-      p.add_option('-t', '--smart-tag',
| 247|    |-                   dest='smart_tag', action='store',
| 248|    |-                   help='smart sync using manifest from a known tag')
| 249|    |-
| 250|    |-    g = p.add_option_group('repo Version options')
| 251|    |-    g.add_option('--no-repo-verify',
| 252|    |-                 dest='no_repo_verify', action='store_true',
| 253|    |-                 help='do not verify repo source code')
| 254|    |-    g.add_option('--repo-upgraded',
| 255|    |-                 dest='repo_upgraded', action='store_true',
| 256|    |-                 help=SUPPRESS_HELP)
| 257|    |-
| 258|    |-  def _FetchProjectList(self, opt, projects, sem, *args, **kwargs):
| 259|    |-    """Main function of the fetch threads when jobs are > 1.
| 260|    |-
| 261|    |-    Delegates most of the work to _FetchHelper.
| 262|    |-
| 263|    |-    Args:
| 264|    |-      opt: Program options returned from optparse.  See _Options().
| 265|    |-      projects: Projects to fetch.
| 266|    |-      sem: We'll release() this semaphore when we exit so that another thread
| 267|    |-          can be started up.
| 268|    |-      *args, **kwargs: Remaining arguments to pass to _FetchHelper. See the
| 269|    |-          _FetchHelper docstring for details.
| 270|    |-    """
| 271|    |-    try:
|    | 187|+    def _Options(self, p, show_smart=True):
|    | 188|+        try:
|    | 189|+            self.jobs = self.manifest.default.sync_j
|    | 190|+        except ManifestParseError:
|    | 191|+            self.jobs = 1
|    | 192|+
|    | 193|+        p.add_option('-f', '--force-broken',
|    | 194|+                     dest='force_broken', action='store_true',
|    | 195|+                     help="continue sync even if a project fails to sync")
|    | 196|+        p.add_option('--force-sync',
|    | 197|+                     dest='force_sync', action='store_true',
|    | 198|+                     help="overwrite an existing git directory if it needs to "
|    | 199|+                          "point to a different object directory. WARNING: this "
|    | 200|+                          "may cause loss of data")
|    | 201|+        p.add_option('-l', '--local-only',
|    | 202|+                     dest='local_only', action='store_true',
|    | 203|+                     help="only update working tree, don't fetch")
|    | 204|+        p.add_option('-n', '--network-only',
|    | 205|+                     dest='network_only', action='store_true',
|    | 206|+                     help="fetch only, don't update working tree")
|    | 207|+        p.add_option('-d', '--detach',
|    | 208|+                     dest='detach_head', action='store_true',
|    | 209|+                     help='detach projects back to manifest revision')
|    | 210|+        p.add_option('-c', '--current-branch',
|    | 211|+                     dest='current_branch_only', action='store_true',
|    | 212|+                     help='fetch only current branch from server')
|    | 213|+        p.add_option('-q', '--quiet',
|    | 214|+                     dest='quiet', action='store_true',
|    | 215|+                     help='be more quiet')
|    | 216|+        p.add_option('-j', '--jobs',
|    | 217|+                     dest='jobs', action='store', type='int',
|    | 218|+                     help="projects to fetch simultaneously (default %d)" % self.jobs)
|    | 219|+        p.add_option('-m', '--manifest-name',
|    | 220|+                     dest='manifest_name',
|    | 221|+                     help='temporary manifest to use for this sync', metavar='NAME.xml')
|    | 222|+        p.add_option('--no-clone-bundle',
|    | 223|+                     dest='no_clone_bundle', action='store_true',
|    | 224|+                     help='disable use of /clone.bundle on HTTP/HTTPS')
|    | 225|+        p.add_option('-u', '--manifest-server-username', action='store',
|    | 226|+                     dest='manifest_server_username',
|    | 227|+                     help='username to authenticate with the manifest server')
|    | 228|+        p.add_option('-p', '--manifest-server-password', action='store',
|    | 229|+                     dest='manifest_server_password',
|    | 230|+                     help='password to authenticate with the manifest server')
|    | 231|+        p.add_option('--fetch-submodules',
|    | 232|+                     dest='fetch_submodules', action='store_true',
|    | 233|+                     help='fetch submodules from server')
|    | 234|+        p.add_option('--no-tags',
|    | 235|+                     dest='no_tags', action='store_true',
|    | 236|+                     help="don't fetch tags")
|    | 237|+        p.add_option('--optimized-fetch',
|    | 238|+                     dest='optimized_fetch', action='store_true',
|    | 239|+                     help='only fetch projects fixed to sha1 if revision does not exist locally')
|    | 240|+        p.add_option('--prune', dest='prune', action='store_true',
|    | 241|+                     help='delete refs that no longer exist on the remote')
|    | 242|+        if show_smart:
|    | 243|+            p.add_option('-s', '--smart-sync',
|    | 244|+                         dest='smart_sync', action='store_true',
|    | 245|+                         help='smart sync using manifest from the latest known good build')
|    | 246|+            p.add_option('-t', '--smart-tag',
|    | 247|+                         dest='smart_tag', action='store',
|    | 248|+                         help='smart sync using manifest from a known tag')
|    | 249|+
|    | 250|+        g = p.add_option_group('repo Version options')
|    | 251|+        g.add_option('--no-repo-verify',
|    | 252|+                     dest='no_repo_verify', action='store_true',
|    | 253|+                     help='do not verify repo source code')
|    | 254|+        g.add_option('--repo-upgraded',
|    | 255|+                     dest='repo_upgraded', action='store_true',
|    | 256|+                     help=SUPPRESS_HELP)
|    | 257|+
|    | 258|+    def _FetchProjectList(self, opt, projects, sem, *args, **kwargs):
|    | 259|+        """Main function of the fetch threads when jobs are > 1.
|    | 260|+
|    | 261|+        Delegates most of the work to _FetchHelper.
|    | 262|+
|    | 263|+        Args:
|    | 264|+          opt: Program options returned from optparse.  See _Options().
|    | 265|+          projects: Projects to fetch.
|    | 266|+          sem: We'll release() this semaphore when we exit so that another thread
|    | 267|+              can be started up.
|    | 268|+          *args, **kwargs: Remaining arguments to pass to _FetchHelper. See the
|    | 269|+              _FetchHelper docstring for details.
|    | 270|+        """
|    | 271|+        try:
|    | 272|+            for project in projects:
|    | 273|+                success = self._FetchHelper(opt, project, *args, **kwargs)
|    | 274|+                if not success and not opt.force_broken:
|    | 275|+                    break
|    | 276|+        finally:
|    | 277|+            sem.release()
|    | 278|+
|    | 279|+    def _FetchHelper(self, opt, project, lock, fetched, pm, err_event):
|    | 280|+        """Fetch git objects for a single project.
|    | 281|+
|    | 282|+        Args:
|    | 283|+          opt: Program options returned from optparse.  See _Options().
|    | 284|+          project: Project object for the project to fetch.
|    | 285|+          lock: Lock for accessing objects that are shared amongst multiple
|    | 286|+              _FetchHelper() threads.
|    | 287|+          fetched: set object that we will add project.gitdir to when we're done
|    | 288|+              (with our lock held).
|    | 289|+          pm: Instance of a Project object.  We will call pm.update() (with our
|    | 290|+              lock held).
|    | 291|+          err_event: We'll set this event in the case of an error (after printing
|    | 292|+              out info about the error).
|    | 293|+
|    | 294|+        Returns:
|    | 295|+          Whether the fetch was successful.
|    | 296|+        """
|    | 297|+        # We'll set to true once we've locked the lock.
|    | 298|+        did_lock = False
|    | 299|+
|    | 300|+        if not opt.quiet:
|    | 301|+            print('Fetching project %s' % project.name)
|    | 302|+
|    | 303|+        # Encapsulate everything in a try/except/finally so that:
|    | 304|+        # - We always set err_event in the case of an exception.
|    | 305|+        # - We always make sure we call sem.release().
|    | 306|+        # - We always make sure we unlock the lock if we locked it.
|    | 307|+        try:
|    | 308|+            try:
|    | 309|+                start = time.time()
|    | 310|+                success = project.Sync_NetworkHalf(
|    | 311|+                  quiet=opt.quiet,
|    | 312|+                  current_branch_only=opt.current_branch_only,
|    | 313|+                  force_sync=opt.force_sync,
|    | 314|+                  clone_bundle=not opt.no_clone_bundle,
|    | 315|+                  no_tags=opt.no_tags, archive=self.manifest.IsArchive,
|    | 316|+                  optimized_fetch=opt.optimized_fetch,
|    | 317|+                  prune=opt.prune)
|    | 318|+                self._fetch_times.Set(project, time.time() - start)
|    | 319|+
|    | 320|+                # Lock around all the rest of the code, since printing, updating a set
|    | 321|+                # and Progress.update() are not thread safe.
|    | 322|+                lock.acquire()
|    | 323|+                did_lock = True
|    | 324|+
|    | 325|+                if not success:
|    | 326|+                    err_event.set()
|    | 327|+                    print('error: Cannot fetch %s' %
|    | 328|+                          project.name, file=sys.stderr)
|    | 329|+                    if opt.force_broken:
|    | 330|+                        print('warn: --force-broken, continuing to sync',
|    | 331|+                              file=sys.stderr)
|    | 332|+                    else:
|    | 333|+                        raise _FetchError()
|    | 334|+
|    | 335|+                fetched.add(project.gitdir)
|    | 336|+                pm.update()
|    | 337|+            except _FetchError:
|    | 338|+                pass
|    | 339|+            except Exception as e:
|    | 340|+                print('error: Cannot fetch %s (%s: %s)'
|    | 341|+                      % (project.name, type(e).__name__, str(e)), file=sys.stderr)
|    | 342|+                err_event.set()
|    | 343|+                raise
|    | 344|+        finally:
|    | 345|+            if did_lock:
|    | 346|+                lock.release()
|    | 347|+
|    | 348|+        return success
|    | 349|+
|    | 350|+    def _Fetch(self, projects, opt):
|    | 351|+        fetched = set()
|    | 352|+        lock = _threading.Lock()
|    | 353|+        pm = Progress('Fetching projects', len(projects))
|    | 354|+
|    | 355|+        objdir_project_map = dict()
| 272| 356|         for project in projects:
| 273|    |-          success = self._FetchHelper(opt, project, *args, **kwargs)
| 274|    |-          if not success and not opt.force_broken:
| 275|    |-            break
| 276|    |-    finally:
| 277|    |-        sem.release()
| 278|    |-
| 279|    |-  def _FetchHelper(self, opt, project, lock, fetched, pm, err_event):
| 280|    |-    """Fetch git objects for a single project.
| 281|    |-
| 282|    |-    Args:
| 283|    |-      opt: Program options returned from optparse.  See _Options().
| 284|    |-      project: Project object for the project to fetch.
| 285|    |-      lock: Lock for accessing objects that are shared amongst multiple
| 286|    |-          _FetchHelper() threads.
| 287|    |-      fetched: set object that we will add project.gitdir to when we're done
| 288|    |-          (with our lock held).
| 289|    |-      pm: Instance of a Project object.  We will call pm.update() (with our
| 290|    |-          lock held).
| 291|    |-      err_event: We'll set this event in the case of an error (after printing
| 292|    |-          out info about the error).
| 293|    |-
| 294|    |-    Returns:
| 295|    |-      Whether the fetch was successful.
| 296|    |-    """
| 297|    |-    # We'll set to true once we've locked the lock.
| 298|    |-    did_lock = False
| 299|    |-
| 300|    |-    if not opt.quiet:
| 301|    |-      print('Fetching project %s' % project.name)
| 302|    |-
| 303|    |-    # Encapsulate everything in a try/except/finally so that:
| 304|    |-    # - We always set err_event in the case of an exception.
| 305|    |-    # - We always make sure we call sem.release().
| 306|    |-    # - We always make sure we unlock the lock if we locked it.
| 307|    |-    try:
| 308|    |-      try:
| 309|    |-        start = time.time()
| 310|    |-        success = project.Sync_NetworkHalf(
| 311|    |-          quiet=opt.quiet,
| 312|    |-          current_branch_only=opt.current_branch_only,
| 313|    |-          force_sync=opt.force_sync,
| 314|    |-          clone_bundle=not opt.no_clone_bundle,
| 315|    |-          no_tags=opt.no_tags, archive=self.manifest.IsArchive,
| 316|    |-          optimized_fetch=opt.optimized_fetch,
| 317|    |-          prune=opt.prune)
| 318|    |-        self._fetch_times.Set(project, time.time() - start)
| 319|    |-
| 320|    |-        # Lock around all the rest of the code, since printing, updating a set
| 321|    |-        # and Progress.update() are not thread safe.
| 322|    |-        lock.acquire()
| 323|    |-        did_lock = True
| 324|    |-
| 325|    |-        if not success:
| 326|    |-          err_event.set()
| 327|    |-          print('error: Cannot fetch %s' % project.name, file=sys.stderr)
| 328|    |-          if opt.force_broken:
| 329|    |-            print('warn: --force-broken, continuing to sync',
| 330|    |-                  file=sys.stderr)
| 331|    |-          else:
| 332|    |-            raise _FetchError()
| 333|    |-
| 334|    |-        fetched.add(project.gitdir)
| 335|    |-        pm.update()
| 336|    |-      except _FetchError:
| 337|    |-        pass
| 338|    |-      except Exception as e:
| 339|    |-        print('error: Cannot fetch %s (%s: %s)' \
| 340|    |-            % (project.name, type(e).__name__, str(e)), file=sys.stderr)
| 341|    |-        err_event.set()
| 342|    |-        raise
| 343|    |-    finally:
| 344|    |-      if did_lock:
| 345|    |-        lock.release()
| 346|    |-
| 347|    |-    return success
| 348|    |-
| 349|    |-  def _Fetch(self, projects, opt):
| 350|    |-    fetched = set()
| 351|    |-    lock = _threading.Lock()
| 352|    |-    pm = Progress('Fetching projects', len(projects))
| 353|    |-
| 354|    |-    objdir_project_map = dict()
| 355|    |-    for project in projects:
| 356|    |-      objdir_project_map.setdefault(project.objdir, []).append(project)
| 357|    |-
| 358|    |-    threads = set()
| 359|    |-    sem = _threading.Semaphore(self.jobs)
| 360|    |-    err_event = _threading.Event()
| 361|    |-    for project_list in objdir_project_map.values():
| 362|    |-      # Check for any errors before running any more tasks.
| 363|    |-      # ...we'll let existing threads finish, though.
| 364|    |-      if err_event.isSet() and not opt.force_broken:
| 365|    |-        break
| 366|    |-
| 367|    |-      sem.acquire()
| 368|    |-      kwargs = dict(opt=opt,
| 369|    |-                    projects=project_list,
| 370|    |-                    sem=sem,
| 371|    |-                    lock=lock,
| 372|    |-                    fetched=fetched,
| 373|    |-                    pm=pm,
| 374|    |-                    err_event=err_event)
| 375|    |-      if self.jobs > 1:
| 376|    |-        t = _threading.Thread(target = self._FetchProjectList,
| 377|    |-                              kwargs = kwargs)
| 378|    |-        # Ensure that Ctrl-C will not freeze the repo process.
| 379|    |-        t.daemon = True
| 380|    |-        threads.add(t)
| 381|    |-        t.start()
| 382|    |-      else:
| 383|    |-        self._FetchProjectList(**kwargs)
| 384|    |-
| 385|    |-    for t in threads:
| 386|    |-      t.join()
| 387|    |-
| 388|    |-    # If we saw an error, exit with code 1 so that other scripts can check.
| 389|    |-    if err_event.isSet():
| 390|    |-      print('\nerror: Exited sync due to fetch errors', file=sys.stderr)
| 391|    |-      sys.exit(1)
| 392|    |-
| 393|    |-    pm.end()
| 394|    |-    self._fetch_times.Save()
| 395|    |-
| 396|    |-    if not self.manifest.IsArchive:
| 397|    |-      self._GCProjects(projects)
| 398|    |-
| 399|    |-    return fetched
| 400|    |-
| 401|    |-  def _GCProjects(self, projects):
| 402|    |-    gc_gitdirs = {}
| 403|    |-    for project in projects:
| 404|    |-      if len(project.manifest.GetProjectsWithName(project.name)) > 1:
| 405|    |-        print('Shared project %s found, disabling pruning.' % project.name)
| 406|    |-        project.bare_git.config('--replace-all', 'gc.pruneExpire', 'never')
| 407|    |-      gc_gitdirs[project.gitdir] = project.bare_git
| 408|    |-
| 409|    |-    has_dash_c = git_require((1, 7, 2))
| 410|    |-    if multiprocessing and has_dash_c:
| 411|    |-      cpu_count = multiprocessing.cpu_count()
| 412|    |-    else:
| 413|    |-      cpu_count = 1
| 414|    |-    jobs = min(self.jobs, cpu_count)
| 415|    |-
| 416|    |-    if jobs < 2:
| 417|    |-      for bare_git in gc_gitdirs.values():
| 418|    |-        bare_git.gc('--auto')
| 419|    |-      return
| 420|    |-
| 421|    |-    config = {'pack.threads': cpu_count / jobs if cpu_count > jobs else 1}
| 422|    |-
| 423|    |-    threads = set()
| 424|    |-    sem = _threading.Semaphore(jobs)
| 425|    |-    err_event = _threading.Event()
| 426|    |-
| 427|    |-    def GC(bare_git):
| 428|    |-      try:
|    | 357|+            objdir_project_map.setdefault(project.objdir, []).append(project)
|    | 358|+
|    | 359|+        threads = set()
|    | 360|+        sem = _threading.Semaphore(self.jobs)
|    | 361|+        err_event = _threading.Event()
|    | 362|+        for project_list in objdir_project_map.values():
|    | 363|+            # Check for any errors before running any more tasks.
|    | 364|+            # ...we'll let existing threads finish, though.
|    | 365|+            if err_event.isSet() and not opt.force_broken:
|    | 366|+                break
|    | 367|+
|    | 368|+            sem.acquire()
|    | 369|+            kwargs = dict(opt=opt,
|    | 370|+                          projects=project_list,
|    | 371|+                          sem=sem,
|    | 372|+                          lock=lock,
|    | 373|+                          fetched=fetched,
|    | 374|+                          pm=pm,
|    | 375|+                          err_event=err_event)
|    | 376|+            if self.jobs > 1:
|    | 377|+                t = _threading.Thread(target=self._FetchProjectList,
|    | 378|+                                      kwargs=kwargs)
|    | 379|+                # Ensure that Ctrl-C will not freeze the repo process.
|    | 380|+                t.daemon = True
|    | 381|+                threads.add(t)
|    | 382|+                t.start()
|    | 383|+            else:
|    | 384|+                self._FetchProjectList(**kwargs)
|    | 385|+
|    | 386|+        for t in threads:
|    | 387|+            t.join()
|    | 388|+
|    | 389|+        # If we saw an error, exit with code 1 so that other scripts can check.
|    | 390|+        if err_event.isSet():
|    | 391|+            print('\nerror: Exited sync due to fetch errors', file=sys.stderr)
|    | 392|+            sys.exit(1)
|    | 393|+
|    | 394|+        pm.end()
|    | 395|+        self._fetch_times.Save()
|    | 396|+
|    | 397|+        if not self.manifest.IsArchive:
|    | 398|+            self._GCProjects(projects)
|    | 399|+
|    | 400|+        return fetched
|    | 401|+
|    | 402|+    def _GCProjects(self, projects):
|    | 403|+        gc_gitdirs = {}
|    | 404|+        for project in projects:
|    | 405|+            if len(project.manifest.GetProjectsWithName(project.name)) > 1:
|    | 406|+                print('Shared project %s found, disabling pruning.' %
|    | 407|+                      project.name)
|    | 408|+                project.bare_git.config(
|    | 409|+                    '--replace-all', 'gc.pruneExpire', 'never')
|    | 410|+            gc_gitdirs[project.gitdir] = project.bare_git
|    | 411|+
|    | 412|+        has_dash_c = git_require((1, 7, 2))
|    | 413|+        if multiprocessing and has_dash_c:
|    | 414|+            cpu_count = multiprocessing.cpu_count()
|    | 415|+        else:
|    | 416|+            cpu_count = 1
|    | 417|+        jobs = min(self.jobs, cpu_count)
|    | 418|+
|    | 419|+        if jobs < 2:
|    | 420|+            for bare_git in gc_gitdirs.values():
|    | 421|+                bare_git.gc('--auto')
|    | 422|+            return
|    | 423|+
|    | 424|+        config = {'pack.threads': cpu_count / jobs if cpu_count > jobs else 1}
|    | 425|+
|    | 426|+        threads = set()
|    | 427|+        sem = _threading.Semaphore(jobs)
|    | 428|+        err_event = _threading.Event()
|    | 429|+
|    | 430|+        def GC(bare_git):
|    | 431|+            try:
|    | 432|+                try:
|    | 433|+                    bare_git.gc('--auto', config=config)
|    | 434|+                except GitError:
|    | 435|+                    err_event.set()
|    | 436|+                except:
|    | 437|+                    err_event.set()
|    | 438|+                    raise
|    | 439|+            finally:
|    | 440|+                sem.release()
|    | 441|+
|    | 442|+        for bare_git in gc_gitdirs.values():
|    | 443|+            if err_event.isSet():
|    | 444|+                break
|    | 445|+            sem.acquire()
|    | 446|+            t = _threading.Thread(target=GC, args=(bare_git,))
|    | 447|+            t.daemon = True
|    | 448|+            threads.add(t)
|    | 449|+            t.start()
|    | 450|+
|    | 451|+        for t in threads:
|    | 452|+            t.join()
|    | 453|+
|    | 454|+        if err_event.isSet():
|    | 455|+            print('\nerror: Exited sync due to gc errors', file=sys.stderr)
|    | 456|+            sys.exit(1)
|    | 457|+
|    | 458|+    def _ReloadManifest(self, manifest_name=None):
|    | 459|+        if manifest_name:
|    | 460|+            # Override calls _Unload already
|    | 461|+            self.manifest.Override(manifest_name)
|    | 462|+        else:
|    | 463|+            self.manifest._Unload()
|    | 464|+
|    | 465|+    def _DeleteProject(self, path):
|    | 466|+        print('Deleting obsolete path %s' % path, file=sys.stderr)
|    | 467|+
|    | 468|+        # Delete the .git directory first, so we're less likely to have a partially
|    | 469|+        # working git repository around. There shouldn't be any git projects here,
|    | 470|+        # so rmtree works.
| 429| 471|         try:
| 430|    |-          bare_git.gc('--auto', config=config)
| 431|    |-        except GitError:
| 432|    |-          err_event.set()
| 433|    |-        except:
| 434|    |-          err_event.set()
| 435|    |-          raise
| 436|    |-      finally:
| 437|    |-        sem.release()
| 438|    |-
| 439|    |-    for bare_git in gc_gitdirs.values():
| 440|    |-      if err_event.isSet():
| 441|    |-        break
| 442|    |-      sem.acquire()
| 443|    |-      t = _threading.Thread(target=GC, args=(bare_git,))
| 444|    |-      t.daemon = True
| 445|    |-      threads.add(t)
| 446|    |-      t.start()
| 447|    |-
| 448|    |-    for t in threads:
| 449|    |-      t.join()
| 450|    |-
| 451|    |-    if err_event.isSet():
| 452|    |-      print('\nerror: Exited sync due to gc errors', file=sys.stderr)
| 453|    |-      sys.exit(1)
| 454|    |-
| 455|    |-  def _ReloadManifest(self, manifest_name=None):
| 456|    |-    if manifest_name:
| 457|    |-      # Override calls _Unload already
| 458|    |-      self.manifest.Override(manifest_name)
| 459|    |-    else:
| 460|    |-      self.manifest._Unload()
| 461|    |-
| 462|    |-  def _DeleteProject(self, path):
| 463|    |-    print('Deleting obsolete path %s' % path, file=sys.stderr)
| 464|    |-
| 465|    |-    # Delete the .git directory first, so we're less likely to have a partially
| 466|    |-    # working git repository around. There shouldn't be any git projects here,
| 467|    |-    # so rmtree works.
| 468|    |-    try:
| 469|    |-      shutil.rmtree(os.path.join(path, '.git'))
| 470|    |-    except OSError:
| 471|    |-      print('Failed to remove %s' % os.path.join(path, '.git'), file=sys.stderr)
| 472|    |-      print('error: Failed to delete obsolete path %s' % path, file=sys.stderr)
| 473|    |-      print('       remove manually, then run sync again', file=sys.stderr)
| 474|    |-      return -1
| 475|    |-
| 476|    |-    # Delete everything under the worktree, except for directories that contain
| 477|    |-    # another git project
| 478|    |-    dirs_to_remove = []
| 479|    |-    failed = False
| 480|    |-    for root, dirs, files in os.walk(path):
| 481|    |-      for f in files:
|    | 472|+            shutil.rmtree(os.path.join(path, '.git'))
|    | 473|+        except OSError:
|    | 474|+            print('Failed to remove %s' %
|    | 475|+                  os.path.join(path, '.git'), file=sys.stderr)
|    | 476|+            print('error: Failed to delete obsolete path %s' %
|    | 477|+                  path, file=sys.stderr)
|    | 478|+            print('       remove manually, then run sync again', file=sys.stderr)
|    | 479|+            return -1
|    | 480|+
|    | 481|+        # Delete everything under the worktree, except for directories that contain
|    | 482|+        # another git project
|    | 483|+        dirs_to_remove = []
|    | 484|+        failed = False
|    | 485|+        for root, dirs, files in os.walk(path):
|    | 486|+            for f in files:
|    | 487|+                try:
|    | 488|+                    os.remove(os.path.join(root, f))
|    | 489|+                except OSError:
|    | 490|+                    print('Failed to remove %s' %
|    | 491|+                          os.path.join(root, f), file=sys.stderr)
|    | 492|+                    failed = True
|    | 493|+            dirs[:] = [d for d in dirs
|    | 494|+                       if not os.path.lexists(os.path.join(root, d, '.git'))]
|    | 495|+            dirs_to_remove += [os.path.join(root, d) for d in dirs
|    | 496|+                               if os.path.join(root, d) not in dirs_to_remove]
|    | 497|+        for d in reversed(dirs_to_remove):
|    | 498|+            if os.path.islink(d):
|    | 499|+                try:
|    | 500|+                    os.remove(d)
|    | 501|+                except OSError:
|    | 502|+                    print('Failed to remove %s' %
|    | 503|+                          os.path.join(root, d), file=sys.stderr)
|    | 504|+                    failed = True
|    | 505|+            elif len(os.listdir(d)) == 0:
|    | 506|+                try:
|    | 507|+                    os.rmdir(d)
|    | 508|+                except OSError:
|    | 509|+                    print('Failed to remove %s' %
|    | 510|+                          os.path.join(root, d), file=sys.stderr)
|    | 511|+                    failed = True
|    | 512|+                    continue
|    | 513|+        if failed:
|    | 514|+            print('error: Failed to delete obsolete path %s' %
|    | 515|+                  path, file=sys.stderr)
|    | 516|+            print('       remove manually, then run sync again', file=sys.stderr)
|    | 517|+            return -1
|    | 518|+
|    | 519|+        # Try deleting parent dirs if they are empty
|    | 520|+        project_dir = path
|    | 521|+        while project_dir != self.manifest.topdir:
|    | 522|+            if len(os.listdir(project_dir)) == 0:
|    | 523|+                os.rmdir(project_dir)
|    | 524|+            else:
|    | 525|+                break
|    | 526|+            project_dir = os.path.dirname(project_dir)
|    | 527|+
|    | 528|+        return 0
|    | 529|+
|    | 530|+    def UpdateProjectList(self):
|    | 531|+        new_project_paths = []
|    | 532|+        for project in self.GetProjects(None, missing_ok=True):
|    | 533|+            if project.relpath:
|    | 534|+                new_project_paths.append(project.relpath)
|    | 535|+        file_name = 'project.list'
|    | 536|+        file_path = os.path.join(self.manifest.repodir, file_name)
|    | 537|+        old_project_paths = []
|    | 538|+
|    | 539|+        if os.path.exists(file_path):
|    | 540|+            fd = open(file_path, 'r')
|    | 541|+            try:
|    | 542|+                old_project_paths = fd.read().split('\n')
|    | 543|+            finally:
|    | 544|+                fd.close()
|    | 545|+            for path in old_project_paths:
|    | 546|+                if not path:
|    | 547|+                    continue
|    | 548|+                if path not in new_project_paths:
|    | 549|+                    # If the path has already been deleted, we don't need to do
|    | 550|+                    # it
|    | 551|+                    gitdir = os.path.join(self.manifest.topdir, path, '.git')
|    | 552|+                    if os.path.exists(gitdir):
|    | 553|+                        project = Project(
|    | 554|+                                       manifest=self.manifest,
|    | 555|+                                       name=path,
|    | 556|+                                       remote=RemoteSpec('origin'),
|    | 557|+                                       gitdir=gitdir,
|    | 558|+                                       objdir=gitdir,
|    | 559|+                                       worktree=os.path.join(
|    | 560|+                                           self.manifest.topdir, path),
|    | 561|+                                       relpath=path,
|    | 562|+                                       revisionExpr='HEAD',
|    | 563|+                                       revisionId=None,
|    | 564|+                                       groups=None)
|    | 565|+
|    | 566|+                        if project.IsDirty():
|    | 567|+                            print('error: Cannot remove project "%s": uncommitted changes '
|    | 568|+                                  'are present' % project.relpath, file=sys.stderr)
|    | 569|+                            print('       commit changes, then run sync again',
|    | 570|+                                  file=sys.stderr)
|    | 571|+                            return -1
|    | 572|+                        elif self._DeleteProject(project.worktree):
|    | 573|+                            return -1
|    | 574|+
|    | 575|+        new_project_paths.sort()
|    | 576|+        fd = open(file_path, 'w')
| 482| 577|         try:
| 483|    |-          os.remove(os.path.join(root, f))
| 484|    |-        except OSError:
| 485|    |-          print('Failed to remove %s' % os.path.join(root, f), file=sys.stderr)
| 486|    |-          failed = True
| 487|    |-      dirs[:] = [d for d in dirs
| 488|    |-                 if not os.path.lexists(os.path.join(root, d, '.git'))]
| 489|    |-      dirs_to_remove += [os.path.join(root, d) for d in dirs
| 490|    |-                         if os.path.join(root, d) not in dirs_to_remove]
| 491|    |-    for d in reversed(dirs_to_remove):
| 492|    |-      if os.path.islink(d):
| 493|    |-        try:
| 494|    |-          os.remove(d)
| 495|    |-        except OSError:
| 496|    |-          print('Failed to remove %s' % os.path.join(root, d), file=sys.stderr)
| 497|    |-          failed = True
| 498|    |-      elif len(os.listdir(d)) == 0:
| 499|    |-        try:
| 500|    |-          os.rmdir(d)
| 501|    |-        except OSError:
| 502|    |-          print('Failed to remove %s' % os.path.join(root, d), file=sys.stderr)
| 503|    |-          failed = True
| 504|    |-          continue
| 505|    |-    if failed:
| 506|    |-      print('error: Failed to delete obsolete path %s' % path, file=sys.stderr)
| 507|    |-      print('       remove manually, then run sync again', file=sys.stderr)
| 508|    |-      return -1
| 509|    |-
| 510|    |-    # Try deleting parent dirs if they are empty
| 511|    |-    project_dir = path
| 512|    |-    while project_dir != self.manifest.topdir:
| 513|    |-      if len(os.listdir(project_dir)) == 0:
| 514|    |-        os.rmdir(project_dir)
| 515|    |-      else:
| 516|    |-        break
| 517|    |-      project_dir = os.path.dirname(project_dir)
| 518|    |-
| 519|    |-    return 0
| 520|    |-
| 521|    |-  def UpdateProjectList(self):
| 522|    |-    new_project_paths = []
| 523|    |-    for project in self.GetProjects(None, missing_ok=True):
| 524|    |-      if project.relpath:
| 525|    |-        new_project_paths.append(project.relpath)
| 526|    |-    file_name = 'project.list'
| 527|    |-    file_path = os.path.join(self.manifest.repodir, file_name)
| 528|    |-    old_project_paths = []
| 529|    |-
| 530|    |-    if os.path.exists(file_path):
| 531|    |-      fd = open(file_path, 'r')
| 532|    |-      try:
| 533|    |-        old_project_paths = fd.read().split('\n')
| 534|    |-      finally:
| 535|    |-        fd.close()
| 536|    |-      for path in old_project_paths:
| 537|    |-        if not path:
| 538|    |-          continue
| 539|    |-        if path not in new_project_paths:
| 540|    |-          # If the path has already been deleted, we don't need to do it
| 541|    |-          gitdir = os.path.join(self.manifest.topdir, path, '.git')
| 542|    |-          if os.path.exists(gitdir):
| 543|    |-            project = Project(
| 544|    |-                           manifest = self.manifest,
| 545|    |-                           name = path,
| 546|    |-                           remote = RemoteSpec('origin'),
| 547|    |-                           gitdir = gitdir,
| 548|    |-                           objdir = gitdir,
| 549|    |-                           worktree = os.path.join(self.manifest.topdir, path),
| 550|    |-                           relpath = path,
| 551|    |-                           revisionExpr = 'HEAD',
| 552|    |-                           revisionId = None,
| 553|    |-                           groups = None)
| 554|    |-
| 555|    |-            if project.IsDirty():
| 556|    |-              print('error: Cannot remove project "%s": uncommitted changes '
| 557|    |-                    'are present' % project.relpath, file=sys.stderr)
| 558|    |-              print('       commit changes, then run sync again',
| 559|    |-                    file=sys.stderr)
| 560|    |-              return -1
| 561|    |-            elif self._DeleteProject(project.worktree):
| 562|    |-              return -1
| 563|    |-
| 564|    |-    new_project_paths.sort()
| 565|    |-    fd = open(file_path, 'w')
| 566|    |-    try:
| 567|    |-      fd.write('\n'.join(new_project_paths))
| 568|    |-      fd.write('\n')
| 569|    |-    finally:
| 570|    |-      fd.close()
| 571|    |-    return 0
| 572|    |-
| 573|    |-  def Execute(self, opt, args):
| 574|    |-    if opt.jobs:
| 575|    |-      self.jobs = opt.jobs
| 576|    |-    if self.jobs > 1:
| 577|    |-      soft_limit, _ = _rlimit_nofile()
| 578|    |-      self.jobs = min(self.jobs, (soft_limit - 5) / 3)
| 579|    |-
| 580|    |-    if opt.network_only and opt.detach_head:
| 581|    |-      print('error: cannot combine -n and -d', file=sys.stderr)
| 582|    |-      sys.exit(1)
| 583|    |-    if opt.network_only and opt.local_only:
| 584|    |-      print('error: cannot combine -n and -l', file=sys.stderr)
| 585|    |-      sys.exit(1)
| 586|    |-    if opt.manifest_name and opt.smart_sync:
| 587|    |-      print('error: cannot combine -m and -s', file=sys.stderr)
| 588|    |-      sys.exit(1)
| 589|    |-    if opt.manifest_name and opt.smart_tag:
| 590|    |-      print('error: cannot combine -m and -t', file=sys.stderr)
| 591|    |-      sys.exit(1)
| 592|    |-    if opt.manifest_server_username or opt.manifest_server_password:
| 593|    |-      if not (opt.smart_sync or opt.smart_tag):
| 594|    |-        print('error: -u and -p may only be combined with -s or -t',
| 595|    |-              file=sys.stderr)
| 596|    |-        sys.exit(1)
| 597|    |-      if None in [opt.manifest_server_username, opt.manifest_server_password]:
| 598|    |-        print('error: both -u and -p must be given', file=sys.stderr)
| 599|    |-        sys.exit(1)
| 600|    |-
| 601|    |-    if opt.manifest_name:
| 602|    |-      self.manifest.Override(opt.manifest_name)
| 603|    |-
| 604|    |-    manifest_name = opt.manifest_name
| 605|    |-    smart_sync_manifest_name = "smart_sync_override.xml"
| 606|    |-    smart_sync_manifest_path = os.path.join(
| 607|    |-      self.manifest.manifestProject.worktree, smart_sync_manifest_name)
| 608|    |-
| 609|    |-    if opt.smart_sync or opt.smart_tag:
| 610|    |-      if not self.manifest.manifest_server:
| 611|    |-        print('error: cannot smart sync: no manifest server defined in '
| 612|    |-              'manifest', file=sys.stderr)
| 613|    |-        sys.exit(1)
| 614|    |-
| 615|    |-      manifest_server = self.manifest.manifest_server
| 616|    |-      if not opt.quiet:
| 617|    |-        print('Using manifest server %s' % manifest_server)
| 618|    |-
| 619|    |-      if not '@' in manifest_server:
| 620|    |-        username = None
| 621|    |-        password = None
| 622|    |-        if opt.manifest_server_username and opt.manifest_server_password:
| 623|    |-          username = opt.manifest_server_username
| 624|    |-          password = opt.manifest_server_password
| 625|    |-        else:
| 626|    |-          try:
| 627|    |-            info = netrc.netrc()
| 628|    |-          except IOError:
| 629|    |-            # .netrc file does not exist or could not be opened
| 630|    |-            pass
| 631|    |-          else:
|    | 578|+            fd.write('\n'.join(new_project_paths))
|    | 579|+            fd.write('\n')
|    | 580|+        finally:
|    | 581|+            fd.close()
|    | 582|+        return 0
|    | 583|+
|    | 584|+    def Execute(self, opt, args):
|    | 585|+        if opt.jobs:
|    | 586|+            self.jobs = opt.jobs
|    | 587|+        if self.jobs > 1:
|    | 588|+            soft_limit, _ = _rlimit_nofile()
|    | 589|+            self.jobs = min(self.jobs, (soft_limit - 5) / 3)
|    | 590|+
|    | 591|+        if opt.network_only and opt.detach_head:
|    | 592|+            print('error: cannot combine -n and -d', file=sys.stderr)
|    | 593|+            sys.exit(1)
|    | 594|+        if opt.network_only and opt.local_only:
|    | 595|+            print('error: cannot combine -n and -l', file=sys.stderr)
|    | 596|+            sys.exit(1)
|    | 597|+        if opt.manifest_name and opt.smart_sync:
|    | 598|+            print('error: cannot combine -m and -s', file=sys.stderr)
|    | 599|+            sys.exit(1)
|    | 600|+        if opt.manifest_name and opt.smart_tag:
|    | 601|+            print('error: cannot combine -m and -t', file=sys.stderr)
|    | 602|+            sys.exit(1)
|    | 603|+        if opt.manifest_server_username or opt.manifest_server_password:
|    | 604|+            if not (opt.smart_sync or opt.smart_tag):
|    | 605|+                print('error: -u and -p may only be combined with -s or -t',
|    | 606|+                      file=sys.stderr)
|    | 607|+                sys.exit(1)
|    | 608|+            if None in [opt.manifest_server_username, opt.manifest_server_password]:
|    | 609|+                print('error: both -u and -p must be given', file=sys.stderr)
|    | 610|+                sys.exit(1)
|    | 611|+
|    | 612|+        if opt.manifest_name:
|    | 613|+            self.manifest.Override(opt.manifest_name)
|    | 614|+
|    | 615|+        manifest_name = opt.manifest_name
|    | 616|+        smart_sync_manifest_name = "smart_sync_override.xml"
|    | 617|+        smart_sync_manifest_path = os.path.join(
|    | 618|+          self.manifest.manifestProject.worktree, smart_sync_manifest_name)
|    | 619|+
|    | 620|+        if opt.smart_sync or opt.smart_tag:
|    | 621|+            if not self.manifest.manifest_server:
|    | 622|+                print('error: cannot smart sync: no manifest server defined in '
|    | 623|+                      'manifest', file=sys.stderr)
|    | 624|+                sys.exit(1)
|    | 625|+
|    | 626|+            manifest_server = self.manifest.manifest_server
|    | 627|+            if not opt.quiet:
|    | 628|+                print('Using manifest server %s' % manifest_server)
|    | 629|+
|    | 630|+            if not '@' in manifest_server:
|    | 631|+                username = None
|    | 632|+                password = None
|    | 633|+                if opt.manifest_server_username and opt.manifest_server_password:
|    | 634|+                    username = opt.manifest_server_username
|    | 635|+                    password = opt.manifest_server_password
|    | 636|+                else:
|    | 637|+                    try:
|    | 638|+                        info = netrc.netrc()
|    | 639|+                    except IOError:
|    | 640|+                        # .netrc file does not exist or could not be opened
|    | 641|+                        pass
|    | 642|+                    else:
|    | 643|+                        try:
|    | 644|+                            parse_result = urllib.parse.urlparse(
|    | 645|+                                manifest_server)
|    | 646|+                            if parse_result.hostname:
|    | 647|+                                auth = info.authenticators(
|    | 648|+                                    parse_result.hostname)
|    | 649|+                                if auth:
|    | 650|+                                    username, _account, password = auth
|    | 651|+                                else:
|    | 652|+                                    print('No credentials found for %s in .netrc'
|    | 653|+                                          % parse_result.hostname, file=sys.stderr)
|    | 654|+                        except netrc.NetrcParseError as e:
|    | 655|+                            print('Error parsing .netrc file: %s' %
|    | 656|+                                  e, file=sys.stderr)
|    | 657|+
|    | 658|+                if (username and password):
|    | 659|+                    manifest_server = manifest_server.replace('://', '://%s:%s@' %
|    | 660|+                                                              (username, password),
|    | 661|+                                                              1)
|    | 662|+
|    | 663|+            transport = PersistentTransport(manifest_server)
|    | 664|+            if manifest_server.startswith('persistent-'):
|    | 665|+                manifest_server = manifest_server[len('persistent-'):]
|    | 666|+
| 632| 667|             try:
| 633|    |-              parse_result = urllib.parse.urlparse(manifest_server)
| 634|    |-              if parse_result.hostname:
| 635|    |-                auth = info.authenticators(parse_result.hostname)
| 636|    |-                if auth:
| 637|    |-                  username, _account, password = auth
|    | 668|+                server = xmlrpc.client.Server(
|    | 669|+                    manifest_server, transport=transport)
|    | 670|+                if opt.smart_sync:
|    | 671|+                    p = self.manifest.manifestProject
|    | 672|+                    b = p.GetBranch(p.CurrentBranch)
|    | 673|+                    branch = b.merge
|    | 674|+                    if branch.startswith(R_HEADS):
|    | 675|+                        branch = branch[len(R_HEADS):]
|    | 676|+
|    | 677|+                    env = os.environ.copy()
|    | 678|+                    if 'SYNC_TARGET' in env:
|    | 679|+                        target = env['SYNC_TARGET']
|    | 680|+                        [success, manifest_str] = server.GetApprovedManifest(
|    | 681|+                            branch, target)
|    | 682|+                    elif 'TARGET_PRODUCT' in env and 'TARGET_BUILD_VARIANT' in env:
|    | 683|+                        target = '%s-%s' % (env['TARGET_PRODUCT'],
|    | 684|+                                            env['TARGET_BUILD_VARIANT'])
|    | 685|+                        [success, manifest_str] = server.GetApprovedManifest(
|    | 686|+                            branch, target)
|    | 687|+                    else:
|    | 688|+                        [success, manifest_str] = server.GetApprovedManifest(
|    | 689|+                            branch)
| 638| 690|                 else:
| 639|    |-                  print('No credentials found for %s in .netrc'
| 640|    |-                        % parse_result.hostname, file=sys.stderr)
| 641|    |-            except netrc.NetrcParseError as e:
| 642|    |-              print('Error parsing .netrc file: %s' % e, file=sys.stderr)
| 643|    |-
| 644|    |-        if (username and password):
| 645|    |-          manifest_server = manifest_server.replace('://', '://%s:%s@' %
| 646|    |-                                                    (username, password),
| 647|    |-                                                    1)
| 648|    |-
| 649|    |-      transport = PersistentTransport(manifest_server)
| 650|    |-      if manifest_server.startswith('persistent-'):
| 651|    |-        manifest_server = manifest_server[len('persistent-'):]
| 652|    |-
| 653|    |-      try:
| 654|    |-        server = xmlrpc.client.Server(manifest_server, transport=transport)
| 655|    |-        if opt.smart_sync:
| 656|    |-          p = self.manifest.manifestProject
| 657|    |-          b = p.GetBranch(p.CurrentBranch)
| 658|    |-          branch = b.merge
| 659|    |-          if branch.startswith(R_HEADS):
| 660|    |-            branch = branch[len(R_HEADS):]
| 661|    |-
| 662|    |-          env = os.environ.copy()
| 663|    |-          if 'SYNC_TARGET' in env:
| 664|    |-            target = env['SYNC_TARGET']
| 665|    |-            [success, manifest_str] = server.GetApprovedManifest(branch, target)
| 666|    |-          elif 'TARGET_PRODUCT' in env and 'TARGET_BUILD_VARIANT' in env:
| 667|    |-            target = '%s-%s' % (env['TARGET_PRODUCT'],
| 668|    |-                                env['TARGET_BUILD_VARIANT'])
| 669|    |-            [success, manifest_str] = server.GetApprovedManifest(branch, target)
| 670|    |-          else:
| 671|    |-            [success, manifest_str] = server.GetApprovedManifest(branch)
| 672|    |-        else:
| 673|    |-          assert(opt.smart_tag)
| 674|    |-          [success, manifest_str] = server.GetManifest(opt.smart_tag)
| 675|    |-
| 676|    |-        if success:
| 677|    |-          manifest_name = smart_sync_manifest_name
| 678|    |-          try:
| 679|    |-            f = open(smart_sync_manifest_path, 'w')
| 680|    |-            try:
| 681|    |-              f.write(manifest_str)
| 682|    |-            finally:
| 683|    |-              f.close()
| 684|    |-          except IOError as e:
| 685|    |-            print('error: cannot write manifest to %s:\n%s'
| 686|    |-                  % (smart_sync_manifest_path, e),
| 687|    |-                  file=sys.stderr)
| 688|    |-            sys.exit(1)
| 689|    |-          self._ReloadManifest(manifest_name)
| 690|    |-        else:
| 691|    |-          print('error: manifest server RPC call failed: %s' %
| 692|    |-                manifest_str, file=sys.stderr)
| 693|    |-          sys.exit(1)
| 694|    |-      except (socket.error, IOError, xmlrpc.client.Fault) as e:
| 695|    |-        print('error: cannot connect to manifest server %s:\n%s'
| 696|    |-              % (self.manifest.manifest_server, e), file=sys.stderr)
| 697|    |-        sys.exit(1)
| 698|    |-      except xmlrpc.client.ProtocolError as e:
| 699|    |-        print('error: cannot connect to manifest server %s:\n%d %s'
| 700|    |-              % (self.manifest.manifest_server, e.errcode, e.errmsg),
| 701|    |-              file=sys.stderr)
| 702|    |-        sys.exit(1)
| 703|    |-    else:  # Not smart sync or smart tag mode
| 704|    |-      if os.path.isfile(smart_sync_manifest_path):
| 705|    |-        try:
| 706|    |-          os.remove(smart_sync_manifest_path)
| 707|    |-        except OSError as e:
| 708|    |-          print('error: failed to remove existing smart sync override manifest: %s' %
| 709|    |-                e, file=sys.stderr)
| 710|    |-
| 711|    |-    rp = self.manifest.repoProject
| 712|    |-    rp.PreSync()
| 713|    |-
| 714|    |-    mp = self.manifest.manifestProject
| 715|    |-    mp.PreSync()
| 716|    |-
| 717|    |-    if opt.repo_upgraded:
| 718|    |-      _PostRepoUpgrade(self.manifest, quiet=opt.quiet)
| 719|    |-
| 720|    |-    if not opt.local_only:
| 721|    |-      mp.Sync_NetworkHalf(quiet=opt.quiet,
| 722|    |-                          current_branch_only=opt.current_branch_only,
| 723|    |-                          no_tags=opt.no_tags,
| 724|    |-                          optimized_fetch=opt.optimized_fetch)
| 725|    |-
| 726|    |-    if mp.HasChanges:
| 727|    |-      syncbuf = SyncBuffer(mp.config)
| 728|    |-      mp.Sync_LocalHalf(syncbuf)
| 729|    |-      if not syncbuf.Finish():
| 730|    |-        sys.exit(1)
| 731|    |-      self._ReloadManifest(manifest_name)
| 732|    |-      if opt.jobs is None:
| 733|    |-        self.jobs = self.manifest.default.sync_j
| 734|    |-
| 735|    |-    if self.gitc_manifest:
| 736|    |-      gitc_manifest_projects = self.GetProjects(args,
| 737|    |-                                                missing_ok=True)
| 738|    |-      gitc_projects = []
| 739|    |-      opened_projects = []
| 740|    |-      for project in gitc_manifest_projects:
| 741|    |-        if project.relpath in self.gitc_manifest.paths and \
| 742|    |-           self.gitc_manifest.paths[project.relpath].old_revision:
| 743|    |-          opened_projects.append(project.relpath)
| 744|    |-        else:
| 745|    |-          gitc_projects.append(project.relpath)
| 746|    |-
| 747|    |-      if not args:
| 748|    |-        gitc_projects = None
| 749|    |-
| 750|    |-      if gitc_projects != [] and not opt.local_only:
| 751|    |-        print('Updating GITC client: %s' % self.gitc_manifest.gitc_client_name)
| 752|    |-        manifest = GitcManifest(self.repodir, self.gitc_manifest.gitc_client_name)
| 753|    |-        if manifest_name:
| 754|    |-          manifest.Override(manifest_name)
| 755|    |-        else:
| 756|    |-          manifest.Override(self.manifest.manifestFile)
| 757|    |-        gitc_utils.generate_gitc_manifest(self.gitc_manifest,
| 758|    |-                                          manifest,
| 759|    |-                                          gitc_projects)
| 760|    |-        print('GITC client successfully synced.')
| 761|    |-
| 762|    |-      # The opened projects need to be synced as normal, therefore we
| 763|    |-      # generate a new args list to represent the opened projects.
| 764|    |-      # TODO: make this more reliable -- if there's a project name/path overlap,
| 765|    |-      # this may choose the wrong project.
| 766|    |-      args = [os.path.relpath(self.manifest.paths[p].worktree, os.getcwd())
| 767|    |-              for p in opened_projects]
| 768|    |-      if not args:
| 769|    |-        return
| 770|    |-    all_projects = self.GetProjects(args,
| 771|    |-                                    missing_ok=True,
| 772|    |-                                    submodules_ok=opt.fetch_submodules)
| 773|    |-
| 774|    |-    self._fetch_times = _FetchTimes(self.manifest)
| 775|    |-    if not opt.local_only:
| 776|    |-      to_fetch = []
| 777|    |-      now = time.time()
| 778|    |-      if _ONE_DAY_S <= (now - rp.LastFetch):
| 779|    |-        to_fetch.append(rp)
| 780|    |-      to_fetch.extend(all_projects)
| 781|    |-      to_fetch.sort(key=self._fetch_times.Get, reverse=True)
| 782|    |-
| 783|    |-      fetched = self._Fetch(to_fetch, opt)
| 784|    |-      _PostRepoFetch(rp, opt.no_repo_verify)
| 785|    |-      if opt.network_only:
| 786|    |-        # bail out now; the rest touches the working tree
| 787|    |-        return
| 788|    |-
| 789|    |-      # Iteratively fetch missing and/or nested unregistered submodules
| 790|    |-      previously_missing_set = set()
| 791|    |-      while True:
| 792|    |-        self._ReloadManifest(manifest_name)
|    | 691|+                    assert(opt.smart_tag)
|    | 692|+                    [success, manifest_str] = server.GetManifest(opt.smart_tag)
|    | 693|+
|    | 694|+                if success:
|    | 695|+                    manifest_name = smart_sync_manifest_name
|    | 696|+                    try:
|    | 697|+                        f = open(smart_sync_manifest_path, 'w')
|    | 698|+                        try:
|    | 699|+                            f.write(manifest_str)
|    | 700|+                        finally:
|    | 701|+                            f.close()
|    | 702|+                    except IOError as e:
|    | 703|+                        print('error: cannot write manifest to %s:\n%s'
|    | 704|+                              % (smart_sync_manifest_path, e),
|    | 705|+                              file=sys.stderr)
|    | 706|+                        sys.exit(1)
|    | 707|+                    self._ReloadManifest(manifest_name)
|    | 708|+                else:
|    | 709|+                    print('error: manifest server RPC call failed: %s' %
|    | 710|+                          manifest_str, file=sys.stderr)
|    | 711|+                    sys.exit(1)
|    | 712|+            except (socket.error, IOError, xmlrpc.client.Fault) as e:
|    | 713|+                print('error: cannot connect to manifest server %s:\n%s'
|    | 714|+                      % (self.manifest.manifest_server, e), file=sys.stderr)
|    | 715|+                sys.exit(1)
|    | 716|+            except xmlrpc.client.ProtocolError as e:
|    | 717|+                print('error: cannot connect to manifest server %s:\n%d %s'
|    | 718|+                      % (self.manifest.manifest_server, e.errcode, e.errmsg),
|    | 719|+                      file=sys.stderr)
|    | 720|+                sys.exit(1)
|    | 721|+        else:  # Not smart sync or smart tag mode
|    | 722|+            if os.path.isfile(smart_sync_manifest_path):
|    | 723|+                try:
|    | 724|+                    os.remove(smart_sync_manifest_path)
|    | 725|+                except OSError as e:
|    | 726|+                    print('error: failed to remove existing smart sync override manifest: %s' %
|    | 727|+                          e, file=sys.stderr)
|    | 728|+
|    | 729|+        rp = self.manifest.repoProject
|    | 730|+        rp.PreSync()
|    | 731|+
|    | 732|+        mp = self.manifest.manifestProject
|    | 733|+        mp.PreSync()
|    | 734|+
|    | 735|+        if opt.repo_upgraded:
|    | 736|+            _PostRepoUpgrade(self.manifest, quiet=opt.quiet)
|    | 737|+
|    | 738|+        if not opt.local_only:
|    | 739|+            mp.Sync_NetworkHalf(quiet=opt.quiet,
|    | 740|+                                current_branch_only=opt.current_branch_only,
|    | 741|+                                no_tags=opt.no_tags,
|    | 742|+                                optimized_fetch=opt.optimized_fetch)
|    | 743|+
|    | 744|+        if mp.HasChanges:
|    | 745|+            syncbuf = SyncBuffer(mp.config)
|    | 746|+            mp.Sync_LocalHalf(syncbuf)
|    | 747|+            if not syncbuf.Finish():
|    | 748|+                sys.exit(1)
|    | 749|+            self._ReloadManifest(manifest_name)
|    | 750|+            if opt.jobs is None:
|    | 751|+                self.jobs = self.manifest.default.sync_j
|    | 752|+
|    | 753|+        if self.gitc_manifest:
|    | 754|+            gitc_manifest_projects = self.GetProjects(args,
|    | 755|+                                                      missing_ok=True)
|    | 756|+            gitc_projects = []
|    | 757|+            opened_projects = []
|    | 758|+            for project in gitc_manifest_projects:
|    | 759|+                if project.relpath in self.gitc_manifest.paths and \
|    | 760|+                   self.gitc_manifest.paths[project.relpath].old_revision:
|    | 761|+                    opened_projects.append(project.relpath)
|    | 762|+                else:
|    | 763|+                    gitc_projects.append(project.relpath)
|    | 764|+
|    | 765|+            if not args:
|    | 766|+                gitc_projects = None
|    | 767|+
|    | 768|+            if gitc_projects != [] and not opt.local_only:
|    | 769|+                print('Updating GITC client: %s' %
|    | 770|+                      self.gitc_manifest.gitc_client_name)
|    | 771|+                manifest = GitcManifest(
|    | 772|+                    self.repodir, self.gitc_manifest.gitc_client_name)
|    | 773|+                if manifest_name:
|    | 774|+                    manifest.Override(manifest_name)
|    | 775|+                else:
|    | 776|+                    manifest.Override(self.manifest.manifestFile)
|    | 777|+                gitc_utils.generate_gitc_manifest(self.gitc_manifest,
|    | 778|+                                                  manifest,
|    | 779|+                                                  gitc_projects)
|    | 780|+                print('GITC client successfully synced.')
|    | 781|+
|    | 782|+            # The opened projects need to be synced as normal, therefore we
|    | 783|+            # generate a new args list to represent the opened projects.
|    | 784|+            # TODO: make this more reliable -- if there's a project name/path overlap,
|    | 785|+            # this may choose the wrong project.
|    | 786|+            args = [os.path.relpath(self.manifest.paths[p].worktree, os.getcwd())
|    | 787|+                    for p in opened_projects]
|    | 788|+            if not args:
|    | 789|+                return
| 793| 790|         all_projects = self.GetProjects(args,
| 794| 791|                                         missing_ok=True,
| 795| 792|                                         submodules_ok=opt.fetch_submodules)
[INFO][02:00:52] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
| 793| 793|         all_projects = self.GetProjects(args,
| 794| 794|                                         missing_ok=True,
| 795| 795|                                         submodules_ok=opt.fetch_submodules)
| 796|    |-        missing = []
|    | 796|+
|    | 797|+        self._fetch_times = _FetchTimes(self.manifest)
|    | 798|+        if not opt.local_only:
|    | 799|+            to_fetch = []
|    | 800|+            now = time.time()
|    | 801|+            if _ONE_DAY_S <= (now - rp.LastFetch):
|    | 802|+                to_fetch.append(rp)
|    | 803|+            to_fetch.extend(all_projects)
|    | 804|+            to_fetch.sort(key=self._fetch_times.Get, reverse=True)
|    | 805|+
|    | 806|+            fetched = self._Fetch(to_fetch, opt)
|    | 807|+            _PostRepoFetch(rp, opt.no_repo_verify)
|    | 808|+            if opt.network_only:
|    | 809|+                # bail out now; the rest touches the working tree
|    | 810|+                return
|    | 811|+
|    | 812|+            # Iteratively fetch missing and/or nested unregistered submodules
|    | 813|+            previously_missing_set = set()
|    | 814|+            while True:
|    | 815|+                self._ReloadManifest(manifest_name)
|    | 816|+                all_projects = self.GetProjects(args,
|    | 817|+                                                missing_ok=True,
|    | 818|+                                                submodules_ok=opt.fetch_submodules)
|    | 819|+                missing = []
|    | 820|+                for project in all_projects:
|    | 821|+                    if project.gitdir not in fetched:
|    | 822|+                        missing.append(project)
|    | 823|+                if not missing:
|    | 824|+                    break
|    | 825|+                # Stop us from non-stopped fetching actually-missing repos: If set of
|    | 826|+                # missing repos has not been changed from last fetch, we break.
|    | 827|+                missing_set = set(p.name for p in missing)
|    | 828|+                if previously_missing_set == missing_set:
|    | 829|+                    break
|    | 830|+                previously_missing_set = missing_set
|    | 831|+                fetched.update(self._Fetch(missing, opt))
|    | 832|+
|    | 833|+        if self.manifest.IsMirror or self.manifest.IsArchive:
|    | 834|+            # bail out now, we have no working tree
|    | 835|+            return
|    | 836|+
|    | 837|+        if self.UpdateProjectList():
|    | 838|+            sys.exit(1)
|    | 839|+
|    | 840|+        syncbuf = SyncBuffer(mp.config,
|    | 841|+                             detach_head=opt.detach_head)
|    | 842|+        pm = Progress('Syncing work tree', len(all_projects))
| 797| 843|         for project in all_projects:
| 798|    |-          if project.gitdir not in fetched:
| 799|    |-            missing.append(project)
| 800|    |-        if not missing:
| 801|    |-          break
| 802|    |-        # Stop us from non-stopped fetching actually-missing repos: If set of
| 803|    |-        # missing repos has not been changed from last fetch, we break.
| 804|    |-        missing_set = set(p.name for p in missing)
| 805|    |-        if previously_missing_set == missing_set:
| 806|    |-          break
| 807|    |-        previously_missing_set = missing_set
| 808|    |-        fetched.update(self._Fetch(missing, opt))
| 809|    |-
| 810|    |-    if self.manifest.IsMirror or self.manifest.IsArchive:
| 811|    |-      # bail out now, we have no working tree
| 812|    |-      return
| 813|    |-
| 814|    |-    if self.UpdateProjectList():
| 815|    |-      sys.exit(1)
| 816|    |-
| 817|    |-    syncbuf = SyncBuffer(mp.config,
| 818|    |-                         detach_head = opt.detach_head)
| 819|    |-    pm = Progress('Syncing work tree', len(all_projects))
| 820|    |-    for project in all_projects:
| 821|    |-      pm.update()
| 822|    |-      if project.worktree:
| 823|    |-        project.Sync_LocalHalf(syncbuf, force_sync=opt.force_sync)
| 824|    |-    pm.end()
| 825|    |-    print(file=sys.stderr)
| 826|    |-    if not syncbuf.Finish():
| 827|    |-      sys.exit(1)
| 828|    |-
| 829|    |-    # If there's a notice that's supposed to print at the end of the sync, print
| 830|    |-    # it now...
| 831|    |-    if self.manifest.notice:
| 832|    |-      print(self.manifest.notice)
|    | 844|+            pm.update()
|    | 845|+            if project.worktree:
|    | 846|+                project.Sync_LocalHalf(syncbuf, force_sync=opt.force_sync)
|    | 847|+        pm.end()
|    | 848|+        print(file=sys.stderr)
|    | 849|+        if not syncbuf.Finish():
|    | 850|+            sys.exit(1)
|    | 851|+
|    | 852|+        # If there's a notice that's supposed to print at the end of the sync, print
|    | 853|+        # it now...
|    | 854|+        if self.manifest.notice:
|    | 855|+            print(self.manifest.notice)
|    | 856|+
| 833| 857| 
| 834| 858| def _PostRepoUpgrade(manifest, quiet=False):
| 835| 859|   wrapper = Wrapper()
[INFO][02:00:52] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
| 832| 832|       print(self.manifest.notice)
| 833| 833| 
| 834| 834| def _PostRepoUpgrade(manifest, quiet=False):
| 835|    |-  wrapper = Wrapper()
| 836|    |-  if wrapper.NeedSetupGnuPG():
| 837|    |-    wrapper.SetupGnuPG(quiet)
| 838|    |-  for project in manifest.projects:
| 839|    |-    if project.Exists:
| 840|    |-      project.PostRepoUpgrade()
|    | 835|+    wrapper = Wrapper()
|    | 836|+    if wrapper.NeedSetupGnuPG():
|    | 837|+        wrapper.SetupGnuPG(quiet)
|    | 838|+    for project in manifest.projects:
|    | 839|+        if project.Exists:
|    | 840|+            project.PostRepoUpgrade()
|    | 841|+
| 841| 842| 
| 842| 843| def _PostRepoFetch(rp, no_repo_verify=False, verbose=False):
| 843| 844|   if rp.HasChanges:
[INFO][02:00:52] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
| 840| 840|       project.PostRepoUpgrade()
| 841| 841| 
| 842| 842| def _PostRepoFetch(rp, no_repo_verify=False, verbose=False):
| 843|    |-  if rp.HasChanges:
| 844|    |-    print('info: A new version of repo is available', file=sys.stderr)
| 845|    |-    print(file=sys.stderr)
| 846|    |-    if no_repo_verify or _VerifyTag(rp):
| 847|    |-      syncbuf = SyncBuffer(rp.config)
| 848|    |-      rp.Sync_LocalHalf(syncbuf)
| 849|    |-      if not syncbuf.Finish():
| 850|    |-        sys.exit(1)
| 851|    |-      print('info: Restarting repo with latest version', file=sys.stderr)
| 852|    |-      raise RepoChangedException(['--repo-upgraded'])
|    | 843|+    if rp.HasChanges:
|    | 844|+        print('info: A new version of repo is available', file=sys.stderr)
|    | 845|+        print(file=sys.stderr)
|    | 846|+        if no_repo_verify or _VerifyTag(rp):
|    | 847|+            syncbuf = SyncBuffer(rp.config)
|    | 848|+            rp.Sync_LocalHalf(syncbuf)
|    | 849|+            if not syncbuf.Finish():
|    | 850|+                sys.exit(1)
|    | 851|+            print('info: Restarting repo with latest version', file=sys.stderr)
|    | 852|+            raise RepoChangedException(['--repo-upgraded'])
|    | 853|+        else:
|    | 854|+            print('warning: Skipped upgrade to unverified version', file=sys.stderr)
| 853| 855|     else:
| 854|    |-      print('warning: Skipped upgrade to unverified version', file=sys.stderr)
| 855|    |-  else:
| 856|    |-    if verbose:
| 857|    |-      print('repo version %s is current' % rp.work_git.describe(HEAD),
| 858|    |-            file=sys.stderr)
|    | 856|+        if verbose:
|    | 857|+            print('repo version %s is current' % rp.work_git.describe(HEAD),
|    | 858|+                  file=sys.stderr)
|    | 859|+
| 859| 860| 
| 860| 861| def _VerifyTag(project):
| 861| 862|   gpg_dir = os.path.expanduser('~/.repoconfig/gnupg')
[INFO][02:00:52] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
| 858| 858|             file=sys.stderr)
| 859| 859| 
| 860| 860| def _VerifyTag(project):
| 861|    |-  gpg_dir = os.path.expanduser('~/.repoconfig/gnupg')
| 862|    |-  if not os.path.exists(gpg_dir):
| 863|    |-    print('warning: GnuPG was not available during last "repo init"\n'
| 864|    |-          'warning: Cannot automatically authenticate repo."""',
| 865|    |-          file=sys.stderr)
|    | 861|+    gpg_dir = os.path.expanduser('~/.repoconfig/gnupg')
|    | 862|+    if not os.path.exists(gpg_dir):
|    | 863|+        print('warning: GnuPG was not available during last "repo init"\n'
|    | 864|+              'warning: Cannot automatically authenticate repo."""',
|    | 865|+              file=sys.stderr)
|    | 866|+        return True
|    | 867|+
|    | 868|+    try:
|    | 869|+        cur = project.bare_git.describe(project.GetRevisionId())
|    | 870|+    except GitError:
|    | 871|+        cur = None
|    | 872|+
|    | 873|+    if not cur \
|    | 874|+       or re.compile(r'^.*-[0-9]{1,}-g[0-9a-f]{1,}$').match(cur):
|    | 875|+        rev = project.revisionExpr
|    | 876|+        if rev.startswith(R_HEADS):
|    | 877|+            rev = rev[len(R_HEADS):]
|    | 878|+
|    | 879|+        print(file=sys.stderr)
|    | 880|+        print("warning: project '%s' branch '%s' is not signed"
|    | 881|+              % (project.name, rev), file=sys.stderr)
|    | 882|+        return False
|    | 883|+
|    | 884|+    env = os.environ.copy()
|    | 885|+    env['GIT_DIR'] = project.gitdir.encode()
|    | 886|+    env['GNUPGHOME'] = gpg_dir.encode()
|    | 887|+
|    | 888|+    cmd = [GIT, 'tag', '-v', cur]
|    | 889|+    proc = subprocess.Popen(cmd,
|    | 890|+                            stdout=subprocess.PIPE,
|    | 891|+                            stderr=subprocess.PIPE,
|    | 892|+                            env=env)
|    | 893|+    out = proc.stdout.read()
|    | 894|+    proc.stdout.close()
|    | 895|+
|    | 896|+    err = proc.stderr.read()
|    | 897|+    proc.stderr.close()
|    | 898|+
|    | 899|+    if proc.wait() != 0:
|    | 900|+        print(file=sys.stderr)
|    | 901|+        print(out, file=sys.stderr)
|    | 902|+        print(err, file=sys.stderr)
|    | 903|+        print(file=sys.stderr)
|    | 904|+        return False
| 866| 905|     return True
| 867| 906| 
| 868| 907|   try:
[INFO][02:00:52] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
| 865| 865|           file=sys.stderr)
| 866| 866|     return True
| 867| 867| 
| 868|    |-  try:
| 869|    |-    cur = project.bare_git.describe(project.GetRevisionId())
| 870|    |-  except GitError:
| 871|    |-    cur = None
| 872|    |-
| 873|    |-  if not cur \
| 874|    |-     or re.compile(r'^.*-[0-9]{1,}-g[0-9a-f]{1,}$').match(cur):
| 875|    |-    rev = project.revisionExpr
| 876|    |-    if rev.startswith(R_HEADS):
| 877|    |-      rev = rev[len(R_HEADS):]
| 878|    |-
| 879|    |-    print(file=sys.stderr)
| 880|    |-    print("warning: project '%s' branch '%s' is not signed"
| 881|    |-          % (project.name, rev), file=sys.stderr)
| 882|    |-    return False
| 883|    |-
| 884|    |-  env = os.environ.copy()
| 885|    |-  env['GIT_DIR'] = project.gitdir.encode()
| 886|    |-  env['GNUPGHOME'] = gpg_dir.encode()
| 887|    |-
| 888|    |-  cmd = [GIT, 'tag', '-v', cur]
| 889|    |-  proc = subprocess.Popen(cmd,
| 890|    |-                          stdout = subprocess.PIPE,
| 891|    |-                          stderr = subprocess.PIPE,
| 892|    |-                          env = env)
| 893|    |-  out = proc.stdout.read()
| 894|    |-  proc.stdout.close()
| 895|    |-
| 896|    |-  err = proc.stderr.read()
| 897|    |-  proc.stderr.close()
| 898|    |-
| 899|    |-  if proc.wait() != 0:
| 900|    |-    print(file=sys.stderr)
| 901|    |-    print(out, file=sys.stderr)
| 902|    |-    print(err, file=sys.stderr)
| 903|    |-    print(file=sys.stderr)
| 904|    |-    return False
| 905|    |-  return True
| 906| 868| 
| 907| 869| class _FetchTimes(object):
| 908| 870|   _ALPHA = 0.5
[INFO][02:00:52] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
| 905| 905|   return True
| 906| 906| 
| 907| 907| class _FetchTimes(object):
| 908|    |-  _ALPHA = 0.5
| 909|    |-
| 910|    |-  def __init__(self, manifest):
| 911|    |-    self._path = os.path.join(manifest.repodir, '.repo_fetchtimes.json')
| 912|    |-    self._times = None
| 913|    |-    self._seen = set()
| 914|    |-
| 915|    |-  def Get(self, project):
| 916|    |-    self._Load()
| 917|    |-    return self._times.get(project.name, _ONE_DAY_S)
| 918|    |-
| 919|    |-  def Set(self, project, t):
| 920|    |-    self._Load()
| 921|    |-    name = project.name
| 922|    |-    old = self._times.get(name, t)
| 923|    |-    self._seen.add(name)
| 924|    |-    a = self._ALPHA
| 925|    |-    self._times[name] = (a*t) + ((1-a) * old)
| 926|    |-
| 927|    |-  def _Load(self):
| 928|    |-    if self._times is None:
| 929|    |-      try:
| 930|    |-        f = open(self._path)
|    | 908|+    _ALPHA = 0.5
|    | 909|+
|    | 910|+    def __init__(self, manifest):
|    | 911|+        self._path = os.path.join(manifest.repodir, '.repo_fetchtimes.json')
|    | 912|+        self._times = None
|    | 913|+        self._seen = set()
|    | 914|+
|    | 915|+    def Get(self, project):
|    | 916|+        self._Load()
|    | 917|+        return self._times.get(project.name, _ONE_DAY_S)
|    | 918|+
|    | 919|+    def Set(self, project, t):
|    | 920|+        self._Load()
|    | 921|+        name = project.name
|    | 922|+        old = self._times.get(name, t)
|    | 923|+        self._seen.add(name)

|    | 924|+        a = self._ALPHA
|    | 925|+        self._times[name] = (a*t) + ((1-a) * old)
|    | 926|+
|    | 927|+    def _Load(self):
|    | 928|+        if self._times is None:
|    | 929|+            try:
|    | 930|+                f = open(self._path)
|    | 931|+                try:
|    | 932|+                    self._times = json.load(f)
|    | 933|+                finally:
|    | 934|+                    f.close()
|    | 935|+            except (IOError, ValueError):
|    | 936|+                try:
|    | 937|+                    os.remove(self._path)
|    | 938|+                except OSError:
|    | 939|+                    pass
|    | 940|+                self._times = {}
|    | 941|+
|    | 942|+    def Save(self):
|    | 943|+        if self._times is None:
|    | 944|+            return
|    | 945|+
|    | 946|+        to_delete = []
|    | 947|+        for name in self._times:
|    | 948|+            if name not in self._seen:
|    | 949|+                to_delete.append(name)
|    | 950|+        for name in to_delete:
|    | 951|+            del self._times[name]
|    | 952|+
| 931| 953|         try:
| 932|    |-          self._times = json.load(f)
| 933|    |-        finally:
| 934|    |-          f.close()
| 935|    |-      except (IOError, ValueError):
| 936|    |-        try:
| 937|    |-          os.remove(self._path)
| 938|    |-        except OSError:
| 939|    |-          pass
| 940|    |-        self._times = {}
| 941|    |-
| 942|    |-  def Save(self):
| 943|    |-    if self._times is None:
| 944|    |-      return
| 945|    |-
| 946|    |-    to_delete = []
| 947|    |-    for name in self._times:
| 948|    |-      if name not in self._seen:
| 949|    |-        to_delete.append(name)
| 950|    |-    for name in to_delete:
| 951|    |-      del self._times[name]
| 952|    |-
| 953|    |-    try:
| 954|    |-      f = open(self._path, 'w')
| 955|    |-      try:
| 956|    |-        json.dump(self._times, f, indent=2)
| 957|    |-      finally:
| 958|    |-        f.close()
| 959|    |-    except (IOError, TypeError):
| 960|    |-      try:
| 961|    |-        os.remove(self._path)
| 962|    |-      except OSError:
| 963|    |-        pass
|    | 954|+            f = open(self._path, 'w')
|    | 955|+            try:
|    | 956|+                json.dump(self._times, f, indent=2)
|    | 957|+            finally:
|    | 958|+                f.close()
|    | 959|+        except (IOError, TypeError):
|    | 960|+            try:
|    | 961|+                os.remove(self._path)
|    | 962|+            except OSError:
|    | 963|+                pass
| 964| 964| 
| 965| 965| # This is a replacement for xmlrpc.client.Transport using urllib2
| 966| 966| # and supporting persistent-http[s]. It cannot change hosts from
[INFO][02:00:52] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/sync.py
|    |++++| /app/subcmds/sync.py
| 966| 966| # and supporting persistent-http[s]. It cannot change hosts from
| 967| 967| # request to request like the normal transport, the real url
| 968| 968| # is passed during initialization.
|    | 969|+
|    | 970|+
| 969| 971| class PersistentTransport(xmlrpc.client.Transport):
| 970|    |-  def __init__(self, orig_host):
| 971|    |-    self.orig_host = orig_host
| 972|    |-
| 973|    |-  def request(self, host, handler, request_body, verbose=False):
| 974|    |-    with GetUrlCookieFile(self.orig_host, not verbose) as (cookiefile, proxy):
| 975|    |-      # Python doesn't understand cookies with the #HttpOnly_ prefix
| 976|    |-      # Since we're only using them for HTTP, copy the file temporarily,
| 977|    |-      # stripping those prefixes away.
| 978|    |-      if cookiefile:
| 979|    |-        tmpcookiefile = tempfile.NamedTemporaryFile()
| 980|    |-        tmpcookiefile.write("# HTTP Cookie File")
| 981|    |-        try:
| 982|    |-          with open(cookiefile) as f:
| 983|    |-            for line in f:
| 984|    |-              if line.startswith("#HttpOnly_"):
| 985|    |-                line = line[len("#HttpOnly_"):]
| 986|    |-              tmpcookiefile.write(line)
| 987|    |-          tmpcookiefile.flush()
| 988|    |-
| 989|    |-          cookiejar = cookielib.MozillaCookieJar(tmpcookiefile.name)
| 990|    |-          try:
| 991|    |-            cookiejar.load()
| 992|    |-          except cookielib.LoadError:
| 993|    |-            cookiejar = cookielib.CookieJar()
| 994|    |-        finally:
| 995|    |-          tmpcookiefile.close()
| 996|    |-      else:
| 997|    |-        cookiejar = cookielib.CookieJar()
| 998|    |-
| 999|    |-      proxyhandler = urllib.request.ProxyHandler
|1000|    |-      if proxy:
|1001|    |-        proxyhandler = urllib.request.ProxyHandler({
|1002|    |-            "http": proxy,
|1003|    |-            "https": proxy })
|1004|    |-
|1005|    |-      opener = urllib.request.build_opener(
|1006|    |-          urllib.request.HTTPCookieProcessor(cookiejar),
|1007|    |-          proxyhandler)
|1008|    |-
|1009|    |-      url = urllib.parse.urljoin(self.orig_host, handler)
|1010|    |-      parse_results = urllib.parse.urlparse(url)
|1011|    |-
|1012|    |-      scheme = parse_results.scheme
|1013|    |-      if scheme == 'persistent-http':
|1014|    |-        scheme = 'http'
|1015|    |-      if scheme == 'persistent-https':
|1016|    |-        # If we're proxying through persistent-https, use http. The
|1017|    |-        # proxy itself will do the https.
|1018|    |-        if proxy:
|1019|    |-          scheme = 'http'
|1020|    |-        else:
|1021|    |-          scheme = 'https'
|1022|    |-
|1023|    |-      # Parse out any authentication information using the base class
|1024|    |-      host, extra_headers, _ = self.get_host_info(parse_results.netloc)
|1025|    |-
|1026|    |-      url = urllib.parse.urlunparse((
|1027|    |-          scheme,
|1028|    |-          host,
|1029|    |-          parse_results.path,
|1030|    |-          parse_results.params,
|1031|    |-          parse_results.query,
|1032|    |-          parse_results.fragment))
|1033|    |-
|1034|    |-      request = urllib.request.Request(url, request_body)
|1035|    |-      if extra_headers is not None:
|1036|    |-        for (name, header) in extra_headers:
|1037|    |-          request.add_header(name, header)
|1038|    |-      request.add_header('Content-Type', 'text/xml')
|1039|    |-      try:
|1040|    |-        response = opener.open(request)
|1041|    |-      except urllib.error.HTTPError as e:
|1042|    |-        if e.code == 501:
|1043|    |-          # We may have been redirected through a login process
|1044|    |-          # but our POST turned into a GET. Retry.
|1045|    |-          response = opener.open(request)
|1046|    |-        else:
|1047|    |-          raise
|1048|    |-
|1049|    |-      p, u = xmlrpc.client.getparser()
|1050|    |-      while 1:
|1051|    |-        data = response.read(1024)
|1052|    |-        if not data:
|1053|    |-          break
|1054|    |-        p.feed(data)
|1055|    |-      p.close()
|1056|    |-      return u.close()
|1057|    |-
|1058|    |-  def close(self):
|1059|    |-    pass
|1060|    |-
|    | 972|+
|    | 973|+    def __init__(self, orig_host):
|    | 974|+        self.orig_host = orig_host
|    | 975|+
|    | 976|+    def request(self, host, handler, request_body, verbose=False):
|    | 977|+        with GetUrlCookieFile(self.orig_host, not verbose) as (cookiefile, proxy):
|    | 978|+            # Python doesn't understand cookies with the #HttpOnly_ prefix
|    | 979|+            # Since we're only using them for HTTP, copy the file temporarily,
|    | 980|+            # stripping those prefixes away.
|    | 981|+            if cookiefile:
|    | 982|+                tmpcookiefile = tempfile.NamedTemporaryFile()
|    | 983|+                tmpcookiefile.write("# HTTP Cookie File")
|    | 984|+                try:
|    | 985|+                    with open(cookiefile) as f:
|    | 986|+                        for line in f:
|    | 987|+                            if line.startswith("#HttpOnly_"):
|    | 988|+                                line = line[len("#HttpOnly_"):]
|    | 989|+                            tmpcookiefile.write(line)
|    | 990|+                    tmpcookiefile.flush()
|    | 991|+
|    | 992|+                    cookiejar = cookielib.MozillaCookieJar(tmpcookiefile.name)
|    | 993|+                    try:
|    | 994|+                        cookiejar.load()
|    | 995|+                    except cookielib.LoadError:
|    | 996|+                        cookiejar = cookielib.CookieJar()
|    | 997|+                finally:
|    | 998|+                    tmpcookiefile.close()
|    | 999|+            else:
|    |1000|+                cookiejar = cookielib.CookieJar()
|    |1001|+
|    |1002|+            proxyhandler = urllib.request.ProxyHandler
|    |1003|+            if proxy:
|    |1004|+                proxyhandler = urllib.request.ProxyHandler({
|    |1005|+                    "http": proxy,
|    |1006|+                    "https": proxy})
|    |1007|+
|    |1008|+            opener = urllib.request.build_opener(
|    |1009|+                urllib.request.HTTPCookieProcessor(cookiejar),
|    |1010|+                proxyhandler)
|    |1011|+
|    |1012|+            url = urllib.parse.urljoin(self.orig_host, handler)
|    |1013|+            parse_results = urllib.parse.urlparse(url)
|    |1014|+
|    |1015|+            scheme = parse_results.scheme
|    |1016|+            if scheme == 'persistent-http':
|    |1017|+                scheme = 'http'
|    |1018|+            if scheme == 'persistent-https':
|    |1019|+                # If we're proxying through persistent-https, use http. The
|    |1020|+                # proxy itself will do the https.
|    |1021|+                if proxy:
|    |1022|+                    scheme = 'http'
|    |1023|+                else:
|    |1024|+                    scheme = 'https'
|    |1025|+
|    |1026|+            # Parse out any authentication information using the base class
|    |1027|+            host, extra_headers, _ = self.get_host_info(parse_results.netloc)
|    |1028|+
|    |1029|+            url = urllib.parse.urlunparse((
|    |1030|+                scheme,
|    |1031|+                host,
|    |1032|+                parse_results.path,
|    |1033|+                parse_results.params,
|    |1034|+                parse_results.query,
|    |1035|+                parse_results.fragment))
|    |1036|+
|    |1037|+            request = urllib.request.Request(url, request_body)
|    |1038|+            if extra_headers is not None:
|    |1039|+                for (name, header) in extra_headers:
|    |1040|+                    request.add_header(name, header)
|    |1041|+            request.add_header('Content-Type', 'text/xml')
|    |1042|+            try:
|    |1043|+                response = opener.open(request)
|    |1044|+            except urllib.error.HTTPError as e:
|    |1045|+                if e.code == 501:
|    |1046|+                    # We may have been redirected through a login process
|    |1047|+                    # but our POST turned into a GET. Retry.
|    |1048|+                    response = opener.open(request)
|    |1049|+                else:
|    |1050|+                    raise
|    |1051|+
|    |1052|+            p, u = xmlrpc.client.getparser()
|    |1053|+            while 1:
|    |1054|+                data = response.read(1024)
|    |1055|+                if not data:
|    |1056|+                    break
|    |1057|+                p.feed(data)
|    |1058|+            p.close()
|    |1059|+            return u.close()
|    |1060|+
|    |1061|+    def close(self):
|    |1062|+        pass
[INFO][02:00:52] Applied 'ShowPatchAction' on 'subcmds/sync.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/gitc_utils.py
|    |++++| /app/gitc_utils.py
|  28|  28| 
|  29|  29| NUM_BATCH_RETRIEVE_REVISIONID = 32
|  30|  30| 
|    |  31|+
|  31|  32| def get_gitc_manifest_dir():
|  32|    |-  return wrapper.Wrapper().get_gitc_manifest_dir()
|    |  33|+    return wrapper.Wrapper().get_gitc_manifest_dir()
|    |  34|+
|  33|  35| 
|  34|  36| def parse_clientdir(gitc_fs_path):
|  35|  37|   return wrapper.Wrapper().gitc_parse_clientdir(gitc_fs_path)
[INFO][02:00:52] Applied 'ShowPatchAction' on 'gitc_utils.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/gitc_utils.py
|    |++++| /app/gitc_utils.py
|  32|  32|   return wrapper.Wrapper().get_gitc_manifest_dir()
|  33|  33| 
|  34|  34| def parse_clientdir(gitc_fs_path):
|  35|    |-  return wrapper.Wrapper().gitc_parse_clientdir(gitc_fs_path)
|    |  35|+    return wrapper.Wrapper().gitc_parse_clientdir(gitc_fs_path)
|    |  36|+
|  36|  37| 
|  37|  38| def _set_project_revisions(projects):
|  38|  39|   """Sets the revisionExpr for a list of projects.
[INFO][02:00:52] Applied 'ShowPatchAction' on 'gitc_utils.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/gitc_utils.py
|    |++++| /app/gitc_utils.py
|  35|  35|   return wrapper.Wrapper().gitc_parse_clientdir(gitc_fs_path)
|  36|  36| 
|  37|  37| def _set_project_revisions(projects):
|  38|    |-  """Sets the revisionExpr for a list of projects.
|    |  38|+    """Sets the revisionExpr for a list of projects.
|  39|  39| 
|  40|    |-  Because of the limit of open file descriptors allowed, length of projects
|  41|    |-  should not be overly large. Recommend calling this function multiple times
|  42|    |-  with each call not exceeding NUM_BATCH_RETRIEVE_REVISIONID projects.
|    |  40|+    Because of the limit of open file descriptors allowed, length of projects
|    |  41|+    should not be overly large. Recommend calling this function multiple times
|    |  42|+    with each call not exceeding NUM_BATCH_RETRIEVE_REVISIONID projects.
|  43|  43| 
|  44|    |-  @param projects: List of project objects to set the revionExpr for.
|  45|    |-  """
|  46|    |-  # Retrieve the commit id for each project based off of it's current
|  47|    |-  # revisionExpr and it is not already a commit id.
|  48|    |-  project_gitcmds = [(
|  49|    |-      project, git_command.GitCommand(None,
|  50|    |-                                      ['ls-remote',
|  51|    |-                                       project.remote.url,
|  52|    |-                                       project.revisionExpr],
|  53|    |-                                      capture_stdout=True, cwd='/tmp'))
|  54|    |-      for project in projects if not git_config.IsId(project.revisionExpr)]
|  55|    |-  for proj, gitcmd in project_gitcmds:
|  56|    |-    if gitcmd.Wait():
|  57|    |-      print('FATAL: Failed to retrieve revisionExpr for %s' % proj)
|  58|    |-      sys.exit(1)
|  59|    |-    revisionExpr = gitcmd.stdout.split('\t')[0]
|  60|    |-    if not revisionExpr:
|  61|    |-      raise(ManifestParseError('Invalid SHA-1 revision project %s (%s)' %
|  62|    |-                               (proj.remote.url, proj.revisionExpr)))
|  63|    |-    proj.revisionExpr = revisionExpr
|    |  44|+    @param projects: List of project objects to set the revionExpr for.
|    |  45|+    """
|    |  46|+    # Retrieve the commit id for each project based off of it's current
|    |  47|+    # revisionExpr and it is not already a commit id.
|    |  48|+    project_gitcmds = [(
|    |  49|+        project, git_command.GitCommand(None,
|    |  50|+                                        ['ls-remote',
|    |  51|+                                         project.remote.url,
|    |  52|+                                         project.revisionExpr],
|    |  53|+                                        capture_stdout=True, cwd='/tmp'))
|    |  54|+                       for project in projects if not git_config.IsId(project.revisionExpr)]
|    |  55|+    for proj, gitcmd in project_gitcmds:
|    |  56|+        if gitcmd.Wait():
|    |  57|+            print('FATAL: Failed to retrieve revisionExpr for %s' % proj)
|    |  58|+            sys.exit(1)
|    |  59|+        revisionExpr = gitcmd.stdout.split('\t')[0]
|    |  60|+        if not revisionExpr:
|    |  61|+            raise(ManifestParseError('Invalid SHA-1 revision project %s (%s)' %
|    |  62|+                                     (proj.remote.url, proj.revisionExpr)))
|    |  63|+        proj.revisionExpr = revisionExpr
|    |  64|+
|  64|  65| 
|  65|  66| def _manifest_groups(manifest):
|  66|  67|   """Returns the manifest group string that should be synced
[INFO][02:00:52] Applied 'ShowPatchAction' on 'gitc_utils.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/gitc_utils.py
|    |++++| /app/gitc_utils.py
|  63|  63|     proj.revisionExpr = revisionExpr
|  64|  64| 
|  65|  65| def _manifest_groups(manifest):
|  66|    |-  """Returns the manifest group string that should be synced
|    |  66|+    """Returns the manifest group string that should be synced
|  67|  67| 
|  68|    |-  This is the same logic used by Command.GetProjects(), which is used during
|  69|    |-  repo sync
|    |  68|+    This is the same logic used by Command.GetProjects(), which is used during
|    |  69|+    repo sync
|  70|  70| 
|  71|    |-  @param manifest: The XmlManifest object
|  72|    |-  """
|  73|    |-  mp = manifest.manifestProject
|  74|    |-  groups = mp.config.GetString('manifest.groups')
|  75|    |-  if not groups:
|  76|    |-    groups = 'default,platform-' + platform.system().lower()
|  77|    |-  return groups
|    |  71|+    @param manifest: The XmlManifest object
|    |  72|+    """
|    |  73|+    mp = manifest.manifestProject
|    |  74|+    groups = mp.config.GetString('manifest.groups')
|    |  75|+    if not groups:
|    |  76|+        groups = 'default,platform-' + platform.system().lower()
|    |  77|+    return groups
|    |  78|+
|  78|  79| 
|  79|  80| def generate_gitc_manifest(gitc_manifest, manifest, paths=None):
|  80|  81|   """Generate a manifest for shafsd to use for this GITC client.
[INFO][02:00:52] Applied 'ShowPatchAction' on 'gitc_utils.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/gitc_utils.py
|    |++++| /app/gitc_utils.py
|  77|  77|   return groups
|  78|  78| 
|  79|  79| def generate_gitc_manifest(gitc_manifest, manifest, paths=None):
|  80|    |-  """Generate a manifest for shafsd to use for this GITC client.
|    |  80|+    """Generate a manifest for shafsd to use for this GITC client.
|  81|  81| 
|  82|    |-  @param gitc_manifest: Current gitc manifest, or None if there isn't one yet.
|  83|    |-  @param manifest: A GitcManifest object loaded with the current repo manifest.
|  84|    |-  @param paths: List of project paths we want to update.
|  85|    |-  """
|    |  82|+    @param gitc_manifest: Current gitc manifest, or None if there isn't one yet.
|    |  83|+    @param manifest: A GitcManifest object loaded with the current repo manifest.
|    |  84|+    @param paths: List of project paths we want to update.
|    |  85|+    """
|  86|  86| 
|  87|    |-  print('Generating GITC Manifest by fetching revision SHAs for each '
|  88|    |-        'project.')
|  89|    |-  if paths is None:
|  90|    |-    paths = manifest.paths.keys()
|    |  87|+    print('Generating GITC Manifest by fetching revision SHAs for each '
|    |  88|+          'project.')
|    |  89|+    if paths is None:
|    |  90|+        paths = manifest.paths.keys()
|  91|  91| 
|  92|    |-  groups = [x for x in re.split(r'[,\s]+', _manifest_groups(manifest)) if x]
|    |  92|+    groups = [x for x in re.split(r'[,\s]+', _manifest_groups(manifest)) if x]
|  93|  93| 
|  94|    |-  # Convert the paths to projects, and filter them to the matched groups.
|  95|    |-  projects = [manifest.paths[p] for p in paths]
|  96|    |-  projects = [p for p in projects if p.MatchesGroups(groups)]
|    |  94|+    # Convert the paths to projects, and filter them to the matched groups.
|    |  95|+    projects = [manifest.paths[p] for p in paths]
|    |  96|+    projects = [p for p in projects if p.MatchesGroups(groups)]
|  97|  97| 
|  98|    |-  if gitc_manifest is not None:
|  99|    |-    for path, proj in manifest.paths.iteritems():
| 100|    |-      if not proj.MatchesGroups(groups):
| 101|    |-        continue
|    |  98|+    if gitc_manifest is not None:
|    |  99|+        for path, proj in manifest.paths.iteritems():
|    | 100|+            if not proj.MatchesGroups(groups):
|    | 101|+                continue
| 102| 102| 
| 103|    |-      if not proj.upstream and not git_config.IsId(proj.revisionExpr):
| 104|    |-        proj.upstream = proj.revisionExpr
|    | 103|+            if not proj.upstream and not git_config.IsId(proj.revisionExpr):
|    | 104|+                proj.upstream = proj.revisionExpr
| 105| 105| 
| 106|    |-      if not path in gitc_manifest.paths:
| 107|    |-        # Any new projects need their first revision, even if we weren't asked
| 108|    |-        # for them.
| 109|    |-        projects.append(proj)
| 110|    |-      elif not path in paths:
| 111|    |-        # And copy revisions from the previous manifest if we're not updating
| 112|    |-        # them now.
| 113|    |-        gitc_proj = gitc_manifest.paths[path]
| 114|    |-        if gitc_proj.old_revision:
| 115|    |-          proj.revisionExpr = None
| 116|    |-          proj.old_revision = gitc_proj.old_revision
| 117|    |-        else:
| 118|    |-          proj.revisionExpr = gitc_proj.revisionExpr
|    | 106|+            if not path in gitc_manifest.paths:
|    | 107|+                # Any new projects need their first revision, even if we weren't asked
|    | 108|+                # for them.
|    | 109|+                projects.append(proj)
|    | 110|+            elif not path in paths:
|    | 111|+                # And copy revisions from the previous manifest if we're not updating
|    | 112|+                # them now.
|    | 113|+                gitc_proj = gitc_manifest.paths[path]
|    | 114|+                if gitc_proj.old_revision:
|    | 115|+                    proj.revisionExpr = None
|    | 116|+                    proj.old_revision = gitc_proj.old_revision
|    | 117|+                else:
|    | 118|+                    proj.revisionExpr = gitc_proj.revisionExpr
| 119| 119| 
| 120|    |-  index = 0
| 121|    |-  while index < len(projects):
| 122|    |-    _set_project_revisions(
| 123|    |-        projects[index:(index+NUM_BATCH_RETRIEVE_REVISIONID)])
| 124|    |-    index += NUM_BATCH_RETRIEVE_REVISIONID
|    | 120|+    index = 0
|    | 121|+    while index < len(projects):
|    | 122|+        _set_project_revisions(
|    | 123|+            projects[index:(index+NUM_BATCH_RETRIEVE_REVISIONID)])
|    | 124|+        index += NUM_BATCH_RETRIEVE_REVISIONID
| 125| 125| 
| 126|    |-  if gitc_manifest is not None:
| 127|    |-    for path, proj in gitc_manifest.paths.iteritems():
| 128|    |-      if proj.old_revision and path in paths:
| 129|    |-        # If we updated a project that has been started, keep the old-revision
| 130|    |-        # updated.
| 131|    |-        repo_proj = manifest.paths[path]
| 132|    |-        repo_proj.old_revision = repo_proj.revisionExpr
| 133|    |-        repo_proj.revisionExpr = None
|    | 126|+    if gitc_manifest is not None:
|    | 127|+        for path, proj in gitc_manifest.paths.iteritems():
|    | 128|+            if proj.old_revision and path in paths:
|    | 129|+                # If we updated a project that has been started, keep the old-revision
|    | 130|+                # updated.
|    | 131|+                repo_proj = manifest.paths[path]
|    | 132|+                repo_proj.old_revision = repo_proj.revisionExpr
|    | 133|+                repo_proj.revisionExpr = None
| 134| 134| 
| 135|    |-  # Convert URLs from relative to absolute.
| 136|    |-  for _name, remote in manifest.remotes.iteritems():
| 137|    |-    remote.fetchUrl = remote.resolvedFetchUrl
|    | 135|+    # Convert URLs from relative to absolute.
|    | 136|+    for _name, remote in manifest.remotes.iteritems():
|    | 137|+        remote.fetchUrl = remote.resolvedFetchUrl
| 138| 138| 
| 139|    |-  # Save the manifest.
| 140|    |-  save_manifest(manifest)
|    | 139|+    # Save the manifest.
|    | 140|+    save_manifest(manifest)
|    | 141|+
| 141| 142| 
| 142| 143| def save_manifest(manifest, client_dir=None):
| 143| 144|   """Save the manifest file in the client_dir.
[INFO][02:00:52] Applied 'ShowPatchAction' on 'gitc_utils.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/gitc_utils.py
|    |++++| /app/gitc_utils.py
| 140| 140|   save_manifest(manifest)
| 141| 141| 
| 142| 142| def save_manifest(manifest, client_dir=None):
| 143|    |-  """Save the manifest file in the client_dir.
|    | 143|+    """Save the manifest file in the client_dir.
| 144| 144| 
| 145|    |-  @param client_dir: Client directory to save the manifest in.
| 146|    |-  @param manifest: Manifest object to save.
| 147|    |-  """
| 148|    |-  if not client_dir:
| 149|    |-    client_dir = manifest.gitc_client_dir
| 150|    |-  with open(os.path.join(client_dir, '.manifest'), 'w') as f:
| 151|    |-    manifest.Save(f, groups=_manifest_groups(manifest))
| 152|    |-  # TODO(sbasi/jorg): Come up with a solution to remove the sleep below.
| 153|    |-  # Give the GITC filesystem time to register the manifest changes.
| 154|    |-  time.sleep(3)
|    | 145|+    @param client_dir: Client directory to save the manifest in.
|    | 146|+    @param manifest: Manifest object to save.
|    | 147|+    """
|    | 148|+    if not client_dir:
|    | 149|+        client_dir = manifest.gitc_client_dir
|    | 150|+    with open(os.path.join(client_dir, '.manifest'), 'w') as f:
|    | 151|+        manifest.Save(f, groups=_manifest_groups(manifest))
|    | 152|+    # TODO(sbasi/jorg): Come up with a solution to remove the sleep below.
|    | 153|+    # Give the GITC filesystem time to register the manifest changes.
|    | 154|+    time.sleep(3)

[INFO][02:00:52] Applied 'ShowPatchAction' on 'gitc_utils.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/trace.py
|    |++++| /app/trace.py
|  19|  19| REPO_TRACE = 'REPO_TRACE'
|  20|  20| 
|  21|  21| try:
|  22|    |-  _TRACE = os.environ[REPO_TRACE] == '1'
|    |  22|+    _TRACE = os.environ[REPO_TRACE] == '1'
|  23|  23| except KeyError:
|  24|    |-  _TRACE = False
|    |  24|+    _TRACE = False
|    |  25|+
|  25|  26| 
|  26|  27| def IsTrace():
|  27|  28|   return _TRACE
[INFO][02:00:52] Applied 'ShowPatchAction' on 'trace.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/trace.py
|    |++++| /app/trace.py
|  24|  24|   _TRACE = False
|  25|  25| 
|  26|  26| def IsTrace():
|  27|    |-  return _TRACE
|    |  27|+    return _TRACE
|    |  28|+
|  28|  29| 
|  29|  30| def SetTrace():

[INFO][02:00:52] Applied 'ShowPatchAction' on 'trace.py' from 'PEP8Bear'.
|  30|  31|   global _TRACE
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/trace.py
|    |++++| /app/trace.py
|  27|  27|   return _TRACE
|  28|  28| 
|  29|  29| def SetTrace():
|  30|    |-  global _TRACE
|  31|    |-  _TRACE = True
|    |  30|+    global _TRACE
|    |  31|+    _TRACE = True
|    |  32|+
|  32|  33| 
|  33|  34| def Trace(fmt, *args):
|  34|  35|   if IsTrace():
[INFO][02:00:52] Applied 'ShowPatchAction' on 'trace.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/trace.py
|    |++++| /app/trace.py
|  31|  31|   _TRACE = True
|  32|  32| 
|  33|  33| def Trace(fmt, *args):
|  34|    |-  if IsTrace():
|  35|    |-    print(fmt % args, file=sys.stderr)
|    |  34|+    if IsTrace():

[INFO][02:00:52] Applied 'ShowPatchAction' on 'trace.py' from 'PEP8Bear'.
|    |  35|+        print(fmt % args, file=sys.stderr)
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_command.py
|    |++++| /app/git_command.py
|  36|  36| _ssh_sock_path = None
|  37|  37| _ssh_clients = []
|  38|  38| 
|    |  39|+
|  39|  40| def ssh_sock(create=True):
|  40|    |-  global _ssh_sock_path
|  41|    |-  if _ssh_sock_path is None:
|  42|    |-    if not create:
|  43|    |-      return None
|  44|    |-    tmp_dir = '/tmp'
|  45|    |-    if not os.path.exists(tmp_dir):
|  46|    |-      tmp_dir = tempfile.gettempdir()
|  47|    |-    _ssh_sock_path = os.path.join(
|  48|    |-      tempfile.mkdtemp('', 'ssh-', tmp_dir),
|  49|    |-      'master-%r@%h:%p')
|  50|    |-  return _ssh_sock_path
|    |  41|+    global _ssh_sock_path
|    |  42|+    if _ssh_sock_path is None:
|    |  43|+        if not create:
|    |  44|+            return None
|    |  45|+        tmp_dir = '/tmp'
|    |  46|+        if not os.path.exists(tmp_dir):
|    |  47|+            tmp_dir = tempfile.gettempdir()
|    |  48|+        _ssh_sock_path = os.path.join(
|    |  49|+          tempfile.mkdtemp('', 'ssh-', tmp_dir),
|    |  50|+          'master-%r@%h:%p')
|    |  51|+    return _ssh_sock_path
|    |  52|+
|  51|  53| 
|  52|  54| def _ssh_proxy():
|  53|  55|   global _ssh_proxy_path
[INFO][02:00:52] Applied 'ShowPatchAction' on 'git_command.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_command.py
|    |++++| /app/git_command.py
|  50|  50|   return _ssh_sock_path
|  51|  51| 
|  52|  52| def _ssh_proxy():
|  53|    |-  global _ssh_proxy_path
|  54|    |-  if _ssh_proxy_path is None:
|  55|    |-    _ssh_proxy_path = os.path.join(
|  56|    |-      os.path.dirname(__file__),
|  57|    |-      'git_ssh')
|  58|    |-  return _ssh_proxy_path
|    |  53|+    global _ssh_proxy_path
|    |  54|+    if _ssh_proxy_path is None:
|    |  55|+        _ssh_proxy_path = os.path.join(
|    |  56|+          os.path.dirname(__file__),
|    |  57|+          'git_ssh')
|    |  58|+    return _ssh_proxy_path
|    |  59|+
|  59|  60| 
|  60|  61| def _add_ssh_client(p):
[INFO][02:00:52] Applied 'ShowPatchAction' on 'git_command.py' from 'PEP8Bear'.
|  61|  62|   _ssh_clients.append(p)
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_command.py
|    |++++| /app/git_command.py
|  58|  58|   return _ssh_proxy_path
|  59|  59| 
|  60|  60| def _add_ssh_client(p):
|  61|    |-  _ssh_clients.append(p)
[INFO][02:00:52] Applied 'ShowPatchAction' on 'git_command.py' from 'PEP8Bear'.
|    |  61|+    _ssh_clients.append(p)
|    |  62|+
|  62|  63| 
|  63|  64| def _remove_ssh_client(p):
|  64|  65|   try:
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_command.py
|    |++++| /app/git_command.py
|  61|  61|   _ssh_clients.append(p)
|  62|  62| 
|  63|  63| def _remove_ssh_client(p):
|  64|    |-  try:
|  65|    |-    _ssh_clients.remove(p)
|  66|    |-  except ValueError:
|  67|    |-    pass
|    |  64|+    try:
|    |  65|+        _ssh_clients.remove(p)
|    |  66|+    except ValueError:
|    |  67|+        pass
|    |  68|+
|  68|  69| 
|  69|  70| def terminate_ssh_clients():
|  70|  71|   global _ssh_clients
[INFO][02:00:52] Applied 'ShowPatchAction' on 'git_command.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_command.py
|    |++++| /app/git_command.py
|  67|  67|     pass
|  68|  68| 
|  69|  69| def terminate_ssh_clients():
|  70|    |-  global _ssh_clients
|  71|    |-  for p in _ssh_clients:
|  72|    |-    try:
|  73|    |-      os.kill(p.pid, SIGTERM)
|  74|    |-      p.wait()
|  75|    |-    except OSError:
|  76|    |-      pass
|  77|    |-  _ssh_clients = []
|    |  70|+    global _ssh_clients
|    |  71|+    for p in _ssh_clients:
|    |  72|+        try:
|    |  73|+            os.kill(p.pid, SIGTERM)
|    |  74|+            p.wait()
|    |  75|+        except OSError:
|    |  76|+            pass
|    |  77|+    _ssh_clients = []
|  78|  78| 
|  79|  79| _git_version = None
|  80|  80| 
[INFO][02:00:52] Applied 'ShowPatchAction' on 'git_command.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_command.py
|    |++++| /app/git_command.py
|  78|  78| 
|  79|  79| _git_version = None
|  80|  80| 
|    |  81|+
|  81|  82| class _sfd(object):
|  82|    |-  """select file descriptor class"""
|  83|    |-  def __init__(self, fd, dest, std_name):
|  84|    |-    assert std_name in ('stdout', 'stderr')
|  85|    |-    self.fd = fd
|  86|    |-    self.dest = dest
|  87|    |-    self.std_name = std_name
|  88|    |-  def fileno(self):
|  89|    |-    return self.fd.fileno()
|    |  83|+    """select file descriptor class"""
|    |  84|+
|    |  85|+    def __init__(self, fd, dest, std_name):
|    |  86|+        assert std_name in ('stdout', 'stderr')
|    |  87|+        self.fd = fd
|    |  88|+        self.dest = dest
|    |  89|+        self.std_name = std_name
|    |  90|+
|    |  91|+    def fileno(self):
|    |  92|+        return self.fd.fileno()
|    |  93|+
|  90|  94| 
|  91|  95| class _GitCall(object):

|  92|  96|   def version(self):
[INFO][02:00:52] Applied 'ShowPatchAction' on 'git_command.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_command.py
|    |++++| /app/git_command.py
|  89|  89|     return self.fd.fileno()
|  90|  90| 
|  91|  91| class _GitCall(object):
|  92|    |-  def version(self):
|  93|    |-    p = GitCommand(None, ['--version'], capture_stdout=True)
|  94|    |-    if p.Wait() == 0:
|  95|    |-      if hasattr(p.stdout, 'decode'):
|  96|    |-        return p.stdout.decode('utf-8')
|  97|    |-      else:
|  98|    |-        return p.stdout
|  99|    |-    return None
| 100|    |-
| 101|    |-  def version_tuple(self):
| 102|    |-    global _git_version
| 103|    |-    if _git_version is None:
| 104|    |-      ver_str = git.version()
| 105|    |-      _git_version = Wrapper().ParseGitVersion(ver_str)
| 106|    |-      if _git_version is None:
| 107|    |-        print('fatal: "%s" unsupported' % ver_str, file=sys.stderr)
|    |  92|+
|    |  93|+    def version(self):
|    |  94|+        p = GitCommand(None, ['--version'], capture_stdout=True)
|    |  95|+        if p.Wait() == 0:
|    |  96|+            if hasattr(p.stdout, 'decode'):
|    |  97|+                return p.stdout.decode('utf-8')
|    |  98|+            else:
|    |  99|+                return p.stdout
|    | 100|+        return None
|    | 101|+
|    | 102|+    def version_tuple(self):
|    | 103|+        global _git_version
|    | 104|+        if _git_version is None:
|    | 105|+            ver_str = git.version()
|    | 106|+            _git_version = Wrapper().ParseGitVersion(ver_str)
|    | 107|+            if _git_version is None:
|    | 108|+                print('fatal: "%s" unsupported' % ver_str, file=sys.stderr)
|    | 109|+                sys.exit(1)
|    | 110|+        return _git_version
|    | 111|+
|    | 112|+    def __getattr__(self, name):
|    | 113|+        name = name.replace('_', '-')
|    | 114|+
|    | 115|+        def fun(*cmdv):
|    | 116|+            command = [name]
|    | 117|+            command.extend(cmdv)
|    | 118|+            return GitCommand(None, command).Wait() == 0
|    | 119|+        return fun
|    | 120|+git = _GitCall()
|    | 121|+
|    | 122|+
|    | 123|+def git_require(min_version, fail=False):
|    | 124|+    git_version = git.version_tuple()
|    | 125|+    if min_version <= git_version:
|    | 126|+        return True
|    | 127|+    if fail:
|    | 128|+        need = '.'.join(map(str, min_version))
|    | 129|+        print('fatal: git %s or later required' % need, file=sys.stderr)
| 108| 130|         sys.exit(1)
| 109|    |-    return _git_version
| 110|    |-
| 111|    |-  def __getattr__(self, name):
| 112|    |-    name = name.replace('_','-')
| 113|    |-    def fun(*cmdv):
| 114|    |-      command = [name]
| 115|    |-      command.extend(cmdv)
| 116|    |-      return GitCommand(None, command).Wait() == 0
| 117|    |-    return fun
| 118|    |-git = _GitCall()
| 119|    |-
| 120|    |-def git_require(min_version, fail=False):
| 121|    |-  git_version = git.version_tuple()
| 122|    |-  if min_version <= git_version:
| 123|    |-    return True
| 124|    |-  if fail:
| 125|    |-    need = '.'.join(map(str, min_version))
| 126|    |-    print('fatal: git %s or later required' % need, file=sys.stderr)
| 127|    |-    sys.exit(1)
| 128|    |-  return False
|    | 131|+    return False
|    | 132|+
| 129| 133| 
| 130| 134| def _setenv(env, name, value):
| 131| 135|   env[name] = value.encode()
[INFO][02:00:53] Applied 'ShowPatchAction' on 'git_command.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/git_command.py
|    |++++| /app/git_command.py
| 128| 128|   return False
| 129| 129| 
| 130| 130| def _setenv(env, name, value):
| 131|    |-  env[name] = value.encode()
|    | 131|+    env[name] = value.encode()
|    | 132|+
| 132| 133| 
| 133| 134| class GitCommand(object):
| 134| 135|   def __init__(self,
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
[INFO][02:00:53] Applied 'ShowPatchAction' on 'git_command.py' from 'PEP8Bear'.
|----|    | /app/git_command.py
|    |++++| /app/git_command.py
| 131| 131|   env[name] = value.encode()
| 132| 132| 
| 133| 133| class GitCommand(object):
| 134|    |-  def __init__(self,
| 135|    |-               project,
| 136|    |-               cmdv,
| 137|    |-               bare = False,
| 138|    |-               provide_stdin = False,
| 139|    |-               capture_stdout = False,
| 140|    |-               capture_stderr = False,
| 141|    |-               disable_editor = False,
| 142|    |-               ssh_proxy = False,
| 143|    |-               cwd = None,
| 144|    |-               gitdir = None):
| 145|    |-    env = os.environ.copy()
| 146|    |-
| 147|    |-    for key in [REPO_TRACE,
| 148|    |-              GIT_DIR,
| 149|    |-              'GIT_ALTERNATE_OBJECT_DIRECTORIES',
| 150|    |-              'GIT_OBJECT_DIRECTORY',
| 151|    |-              'GIT_WORK_TREE',
| 152|    |-              'GIT_GRAFT_FILE',
| 153|    |-              'GIT_INDEX_FILE']:
| 154|    |-      if key in env:
| 155|    |-        del env[key]
| 156|    |-
| 157|    |-    # If we are not capturing std* then need to print it.
| 158|    |-    self.tee = {'stdout': not capture_stdout, 'stderr': not capture_stderr}
| 159|    |-
| 160|    |-    if disable_editor:
| 161|    |-      _setenv(env, 'GIT_EDITOR', ':')
| 162|    |-    if ssh_proxy:
| 163|    |-      _setenv(env, 'REPO_SSH_SOCK', ssh_sock())
| 164|    |-      _setenv(env, 'GIT_SSH', _ssh_proxy())
| 165|    |-    if 'http_proxy' in env and 'darwin' == sys.platform:
| 166|    |-      s = "'http.proxy=%s'" % (env['http_proxy'],)
| 167|    |-      p = env.get('GIT_CONFIG_PARAMETERS')
| 168|    |-      if p is not None:
| 169|    |-        s = p + ' ' + s
| 170|    |-      _setenv(env, 'GIT_CONFIG_PARAMETERS', s)
| 171|    |-    if 'GIT_ALLOW_PROTOCOL' not in env:
| 172|    |-      _setenv(env, 'GIT_ALLOW_PROTOCOL',
| 173|    |-              'file:git:http:https:ssh:persistent-http:persistent-https:sso:rpc')
| 174|    |-
| 175|    |-    if project:
| 176|    |-      if not cwd:
| 177|    |-        cwd = project.worktree
| 178|    |-      if not gitdir:
| 179|    |-        gitdir = project.gitdir
| 180|    |-
| 181|    |-    command = [GIT]
| 182|    |-    if bare:
| 183|    |-      if gitdir:
| 184|    |-        _setenv(env, GIT_DIR, gitdir)
| 185|    |-      cwd = None
| 186|    |-    command.append(cmdv[0])
| 187|    |-    # Need to use the --progress flag for fetch/clone so output will be
| 188|    |-    # displayed as by default git only does progress output if stderr is a TTY.
| 189|    |-    if sys.stderr.isatty() and cmdv[0] in ('fetch', 'clone'):
| 190|    |-      if '--progress' not in cmdv and '--quiet' not in cmdv:
| 191|    |-        command.append('--progress')
| 192|    |-    command.extend(cmdv[1:])
| 193|    |-
| 194|    |-    if provide_stdin:
| 195|    |-      stdin = subprocess.PIPE
| 196|    |-    else:
| 197|    |-      stdin = None
| 198|    |-
| 199|    |-    stdout = subprocess.PIPE
| 200|    |-    stderr = subprocess.PIPE
| 201|    |-
| 202|    |-    if IsTrace():
| 203|    |-      global LAST_CWD
| 204|    |-      global LAST_GITDIR
| 205|    |-
| 206|    |-      dbg = ''
| 207|    |-
| 208|    |-      if cwd and LAST_CWD != cwd:
| 209|    |-        if LAST_GITDIR or LAST_CWD:
| 210|    |-          dbg += '\n'
| 211|    |-        dbg += ': cd %s\n' % cwd
| 212|    |-        LAST_CWD = cwd
| 213|    |-
| 214|    |-      if GIT_DIR in env and LAST_GITDIR != env[GIT_DIR]:
| 215|    |-        if LAST_GITDIR or LAST_CWD:
| 216|    |-          dbg += '\n'
| 217|    |-        dbg += ': export GIT_DIR=%s\n' % env[GIT_DIR]
| 218|    |-        LAST_GITDIR = env[GIT_DIR]
| 219|    |-
| 220|    |-      dbg += ': '
| 221|    |-      dbg += ' '.join(command)
| 222|    |-      if stdin == subprocess.PIPE:
| 223|    |-        dbg += ' 0<|'
| 224|    |-      if stdout == subprocess.PIPE:
| 225|    |-        dbg += ' 1>|'
| 226|    |-      if stderr == subprocess.PIPE:
| 227|    |-        dbg += ' 2>|'
| 228|    |-      Trace('%s', dbg)
| 229|    |-
| 230|    |-    try:
| 231|    |-      p = subprocess.Popen(command,
| 232|    |-                           cwd = cwd,
| 233|    |-                           env = env,
| 234|    |-                           stdin = stdin,
| 235|    |-                           stdout = stdout,
| 236|    |-                           stderr = stderr)
| 237|    |-    except Exception as e:
| 238|    |-      raise GitError('%s: %s' % (command[1], e))
| 239|    |-
| 240|    |-    if ssh_proxy:
| 241|    |-      _add_ssh_client(p)
| 242|    |-
| 243|    |-    self.process = p
| 244|    |-    self.stdin = p.stdin
| 245|    |-
| 246|    |-  def Wait(self):
| 247|    |-    try:
| 248|    |-      p = self.process
| 249|    |-      rc = self._CaptureOutput()
| 250|    |-    finally:
| 251|    |-      _remove_ssh_client(p)
| 252|    |-    return rc
| 253|    |-
| 254|    |-  def _CaptureOutput(self):
| 255|    |-    p = self.process
| 256|    |-    s_in = [_sfd(p.stdout, sys.stdout, 'stdout'),
| 257|    |-            _sfd(p.stderr, sys.stderr, 'stderr')]
| 258|    |-    self.stdout = ''
| 259|    |-    self.stderr = ''
| 260|    |-
| 261|    |-    for s in s_in:
| 262|    |-      flags = fcntl.fcntl(s.fd, fcntl.F_GETFL)
| 263|    |-      fcntl.fcntl(s.fd, fcntl.F_SETFL, flags | os.O_NONBLOCK)
| 264|    |-
| 265|    |-    while s_in:
| 266|    |-      in_ready, _, _ = select.select(s_in, [], [])
| 267|    |-      for s in in_ready:
| 268|    |-        buf = s.fd.read(4096)
| 269|    |-        if not buf:
| 270|    |-          s_in.remove(s)
| 271|    |-          continue
| 272|    |-        if not hasattr(buf, 'encode'):
| 273|    |-          buf = buf.decode()
| 274|    |-        if s.std_name == 'stdout':
| 275|    |-          self.stdout += buf
|    | 134|+
|    | 135|+    def __init__(self,
|    | 136|+                 project,
|    | 137|+                 cmdv,
|    | 138|+                 bare=False,
|    | 139|+                 provide_stdin=False,
|    | 140|+                 capture_stdout=False,
|    | 141|+                 capture_stderr=False,
|    | 142|+                 disable_editor=False,
|    | 143|+                 ssh_proxy=False,
|    | 144|+                 cwd=None,
|    | 145|+                 gitdir=None):
|    | 146|+        env = os.environ.copy()
|    | 147|+
|    | 148|+        for key in [REPO_TRACE,
|    | 149|+                    GIT_DIR,
|    | 150|+                    'GIT_ALTERNATE_OBJECT_DIRECTORIES',
|    | 151|+                    'GIT_OBJECT_DIRECTORY',
|    | 152|+                    'GIT_WORK_TREE',
|    | 153|+                    'GIT_GRAFT_FILE',
|    | 154|+                    'GIT_INDEX_FILE']:
|    | 155|+            if key in env:
|    | 156|+                del env[key]
|    | 157|+
|    | 158|+        # If we are not capturing std* then need to print it.
|    | 159|+        self.tee = {'stdout': not capture_stdout, 'stderr': not capture_stderr}
|    | 160|+
|    | 161|+        if disable_editor:
|    | 162|+            _setenv(env, 'GIT_EDITOR', ':')
|    | 163|+        if ssh_proxy:
|    | 164|+            _setenv(env, 'REPO_SSH_SOCK', ssh_sock())
|    | 165|+            _setenv(env, 'GIT_SSH', _ssh_proxy())
|    | 166|+        if 'http_proxy' in env and 'darwin' == sys.platform:
|    | 167|+            s = "'http.proxy=%s'" % (env['http_proxy'],)
|    | 168|+            p = env.get('GIT_CONFIG_PARAMETERS')
|    | 169|+            if p is not None:
|    | 170|+                s = p + ' ' + s
|    | 171|+            _setenv(env, 'GIT_CONFIG_PARAMETERS', s)
|    | 172|+        if 'GIT_ALLOW_PROTOCOL' not in env:
|    | 173|+            _setenv(env, 'GIT_ALLOW_PROTOCOL',
|    | 174|+                    'file:git:http:https:ssh:persistent-http:persistent-https:sso:rpc')
|    | 175|+
|    | 176|+        if project:
|    | 177|+            if not cwd:
|    | 178|+                cwd = project.worktree
|    | 179|+            if not gitdir:
|    | 180|+                gitdir = project.gitdir
|    | 181|+
|    | 182|+        command = [GIT]
|    | 183|+        if bare:
|    | 184|+            if gitdir:
|    | 185|+                _setenv(env, GIT_DIR, gitdir)
|    | 186|+            cwd = None
|    | 187|+        command.append(cmdv[0])
|    | 188|+        # Need to use the --progress flag for fetch/clone so output will be
|    | 189|+        # displayed as by default git only does progress output if stderr is a
|    | 190|+        # TTY.
|    | 191|+        if sys.stderr.isatty() and cmdv[0] in ('fetch', 'clone'):
|    | 192|+            if '--progress' not in cmdv and '--quiet' not in cmdv:
|    | 193|+                command.append('--progress')
|    | 194|+        command.extend(cmdv[1:])
|    | 195|+
|    | 196|+        if provide_stdin:
|    | 197|+            stdin = subprocess.PIPE
| 276| 198|         else:
| 277|    |-          self.stderr += buf
| 278|    |-        if self.tee[s.std_name]:
| 279|    |-          s.dest.write(buf)
| 280|    |-          s.dest.flush()
| 281|    |-    return p.wait()
|    | 199|+            stdin = None
|    | 200|+
|    | 201|+        stdout = subprocess.PIPE
|    | 202|+        stderr = subprocess.PIPE
|    | 203|+
|    | 204|+        if IsTrace():
|    | 205|+            global LAST_CWD
|    | 206|+            global LAST_GITDIR
|    | 207|+
|    | 208|+            dbg = ''
|    | 209|+
|    | 210|+            if cwd and LAST_CWD != cwd:
|    | 211|+                if LAST_GITDIR or LAST_CWD:
|    | 212|+                    dbg += '\n'
|    | 213|+                dbg += ': cd %s\n' % cwd
|    | 214|+                LAST_CWD = cwd
|    | 215|+
|    | 216|+            if GIT_DIR in env and LAST_GITDIR != env[GIT_DIR]:
|    | 217|+                if LAST_GITDIR or LAST_CWD:
|    | 218|+                    dbg += '\n'
|    | 219|+                dbg += ': export GIT_DIR=%s\n' % env[GIT_DIR]
|    | 220|+                LAST_GITDIR = env[GIT_DIR]
|    | 221|+
|    | 222|+            dbg += ': '
|    | 223|+            dbg += ' '.join(command)
|    | 224|+            if stdin == subprocess.PIPE:
|    | 225|+                dbg += ' 0<|'
|    | 226|+            if stdout == subprocess.PIPE:
|    | 227|+                dbg += ' 1>|'
|    | 228|+            if stderr == subprocess.PIPE:
|    | 229|+                dbg += ' 2>|'
|    | 230|+            Trace('%s', dbg)
|    | 231|+
|    | 232|+        try:
|    | 233|+            p = subprocess.Popen(command,
|    | 234|+                                 cwd=cwd,
|    | 235|+                                 env=env,
|    | 236|+                                 stdin=stdin,
|    | 237|+                                 stdout=stdout,
|    | 238|+                                 stderr=stderr)
|    | 239|+        except Exception as e:
|    | 240|+            raise GitError('%s: %s' % (command[1], e))
|    | 241|+
|    | 242|+        if ssh_proxy:
|    | 243|+            _add_ssh_client(p)
|    | 244|+
|    | 245|+        self.process = p
|    | 246|+        self.stdin = p.stdin
|    | 247|+
|    | 248|+    def Wait(self):
|    | 249|+        try:
|    | 250|+            p = self.process
|    | 251|+            rc = self._CaptureOutput()
|    | 252|+        finally:
|    | 253|+            _remove_ssh_client(p)
|    | 254|+        return rc
|    | 255|+
|    | 256|+    def _CaptureOutput(self):
|    | 257|+        p = self.process
|    | 258|+        s_in = [_sfd(p.stdout, sys.stdout, 'stdout'),
|    | 259|+                _sfd(p.stderr, sys.stderr, 'stderr')]
|    | 260|+        self.stdout = ''
|    | 261|+        self.stderr = ''
|    | 262|+
|    | 263|+        for s in s_in:
|    | 264|+            flags = fcntl.fcntl(s.fd, fcntl.F_GETFL)
|    | 265|+            fcntl.fcntl(s.fd, fcntl.F_SETFL, flags | os.O_NONBLOCK)
|    | 266|+
|    | 267|+        while s_in:
|    | 268|+            in_ready, _, _ = select.select(s_in, [], [])
|    | 269|+            for s in in_ready:
|    | 270|+                buf = s.fd.read(4096)
|    | 271|+                if not buf:
|    | 272|+                    s_in.remove(s)
|    | 273|+                    continue
|    | 274|+                if not hasattr(buf, 'encode'):
|    | 275|+                    buf = buf.decode()
|    | 276|+                if s.std_name == 'stdout':
|    | 277|+                    self.stdout += buf
|    | 278|+                else:
|    | 279|+                    self.stderr += buf
|    | 280|+                if self.tee[s.std_name]:
|    | 281|+                    s.dest.write(buf)
|    | 282|+                    s.dest.flush()
|    | 283|+        return p.wait()
[INFO][02:00:53] Applied 'ShowPatchAction' on 'git_command.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/abandon.py
|    |++++| /app/subcmds/abandon.py
|  20|  20| from git_command import git
|  21|  21| from progress import Progress
|  22|  22| 
|    |  23|+
|  23|  24| class Abandon(Command):
|  24|    |-  common = True
|  25|    |-  helpSummary = "Permanently abandon a development branch"
|  26|    |-  helpUsage = """
|    |  25|+    common = True
|    |  26|+    helpSummary = "Permanently abandon a development branch"
|    |  27|+    helpUsage = """
|  27|  28| %prog [--all | <branchname>] [<project>...]
|  28|  29| 
|  29|  30| This subcommand permanently abandons a development branch by
[INFO][02:00:53] Applied 'ShowPatchAction' on 'subcmds/abandon.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/abandon.py
|    |++++| /app/subcmds/abandon.py
|  31|  31| 
|  32|  32| It is equivalent to "git branch -D <branchname>".
|  33|  33| """
|  34|    |-  def _Options(self, p):
|  35|    |-    p.add_option('--all',
|  36|    |-                 dest='all', action='store_true',
|  37|    |-                 help='delete all branches in all projects')
|  38|  34| 
|  39|    |-  def Execute(self, opt, args):
|  40|    |-    if not opt.all and not args:
|  41|    |-      self.Usage()
|    |  35|+    def _Options(self, p):
|    |  36|+        p.add_option('--all',
|    |  37|+                     dest='all', action='store_true',
|    |  38|+                     help='delete all branches in all projects')
|  42|  39| 
|  43|    |-    if not opt.all:
|  44|    |-      nb = args[0]
|  45|    |-      if not git.check_ref_format('heads/%s' % nb):
|  46|    |-        print("error: '%s' is not a valid name" % nb, file=sys.stderr)
|  47|    |-        sys.exit(1)
|  48|    |-    else:
|  49|    |-      args.insert(0,None)
|  50|    |-      nb = "'All local branches'"
|    |  40|+    def Execute(self, opt, args):
|    |  41|+        if not opt.all and not args:
|    |  42|+            self.Usage()
|  51|  43| 
|  52|    |-    err = defaultdict(list)
|  53|    |-    success = defaultdict(list)
|  54|    |-    all_projects = self.GetProjects(args[1:])
|    |  44|+        if not opt.all:
|    |  45|+            nb = args[0]
|    |  46|+            if not git.check_ref_format('heads/%s' % nb):
|    |  47|+                print("error: '%s' is not a valid name" % nb, file=sys.stderr)
|    |  48|+                sys.exit(1)
|    |  49|+        else:
|    |  50|+            args.insert(0, None)
|    |  51|+            nb = "'All local branches'"
|  55|  52| 
|  56|    |-    pm = Progress('Abandon %s' % nb, len(all_projects))
|  57|    |-    for project in all_projects:
|  58|    |-      pm.update()
|    |  53|+        err = defaultdict(list)
|    |  54|+        success = defaultdict(list)
|    |  55|+        all_projects = self.GetProjects(args[1:])
|  59|  56| 
|  60|    |-      if opt.all:
|  61|    |-        branches = project.GetBranches().keys()
|  62|    |-      else:
|  63|    |-        branches = [nb]
|    |  57|+        pm = Progress('Abandon %s' % nb, len(all_projects))
|    |  58|+        for project in all_projects:
|    |  59|+            pm.update()
|  64|  60| 
|  65|    |-      for name in branches:
|  66|    |-        status = project.AbandonBranch(name)
|  67|    |-        if status is not None:
|  68|    |-          if status:
|  69|    |-            success[name].append(project)
|  70|    |-          else:
|  71|    |-            err[name].append(project)
|  72|    |-    pm.end()
|    |  61|+            if opt.all:
|    |  62|+                branches = project.GetBranches().keys()
|    |  63|+            else:
|    |  64|+                branches = [nb]
|  73|  65| 
|  74|    |-    width = 25
|  75|    |-    for name in branches:
|  76|    |-      if width < len(name):
|  77|    |-        width = len(name)
|    |  66|+            for name in branches:
|    |  67|+                status = project.AbandonBranch(name)
|    |  68|+                if status is not None:
|    |  69|+                    if status:
|    |  70|+                        success[name].append(project)
|    |  71|+                    else:
|    |  72|+                        err[name].append(project)
|    |  73|+        pm.end()
|  78|  74| 
|  79|    |-    if err:
|  80|    |-      for br in err.keys():
|  81|    |-        err_msg = "error: cannot abandon %s" %br
|  82|    |-        print(err_msg, file=sys.stderr)
|  83|    |-        for proj in err[br]:
|  84|    |-          print(' '*len(err_msg) + " | %s" % p.relpath, file=sys.stderr)
|  85|    |-      sys.exit(1)
|  86|    |-    elif not success:
|  87|    |-      print('error: no project has local branch(es) : %s' % nb,
|  88|    |-            file=sys.stderr)
|  89|    |-      sys.exit(1)
|  90|    |-    else:
|  91|    |-      print('Abandoned branches:', file=sys.stderr)
|  92|    |-      for br in success.keys():
|  93|    |-        if len(all_projects) > 1 and len(all_projects) == len(success[br]):
|  94|    |-          result = "all project"
|    |  75|+        width = 25
|    |  76|+        for name in branches:
|    |  77|+            if width < len(name):
|    |  78|+                width = len(name)
|    |  79|+
|    |  80|+        if err:
|    |  81|+            for br in err.keys():
|    |  82|+                err_msg = "error: cannot abandon %s" % br
|    |  83|+                print(err_msg, file=sys.stderr)
|    |  84|+                for proj in err[br]:
|    |  85|+                    print(' '*len(err_msg) + " | %s" %
|    |  86|+                          p.relpath, file=sys.stderr)
|    |  87|+            sys.exit(1)
|    |  88|+        elif not success:
|    |  89|+            print('error: no project has local branch(es) : %s' % nb,
|    |  90|+                  file=sys.stderr)
|    |  91|+            sys.exit(1)
|  95|  92|         else:
|  96|    |-          result = "%s" % (
|  97|    |-            ('\n'+' '*width + '| ').join(p.relpath for p in success[br]))
|  98|    |-        print("%s%s| %s\n" % (br,' '*(width-len(br)), result),file=sys.stderr)
|    |  93|+            print('Abandoned branches:', file=sys.stderr)
|    |  94|+            for br in success.keys():
|    |  95|+                if len(all_projects) > 1 and len(all_projects) == len(success[br]):
|    |  96|+                    result = "all project"
|    |  97|+                else:
|    |  98|+                    result = "%s" % (
|    |  99|+                      ('\n'+' '*width + '| ').join(p.relpath for p in success[br]))
|    | 100|+                print("%s%s| %s\n" %
|    | 101|+                      (br, ' '*(width-len(br)), result), file=sys.stderr)
[INFO][02:00:53] Applied 'ShowPatchAction' on 'subcmds/abandon.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/init.py
|    |++++| /app/subcmds/init.py
|  22|  22| 
|  23|  23| from pyversion import is_python3
|  24|  24| if is_python3():
|  25|    |-  import urllib.parse
|    |  25|+    import urllib.parse
|  26|  26| else:
|  27|    |-  import imp
|  28|    |-  import urlparse
|  29|    |-  urllib = imp.new_module('urllib')
|  30|    |-  urllib.parse = urlparse
|    |  27|+    import imp
|    |  28|+    import urlparse
|    |  29|+    urllib = imp.new_module('urllib')
|    |  30|+    urllib.parse = urlparse
|  31|  31| 
|  32|  32| from color import Coloring
|  33|  33| from command import InteractiveCommand, MirrorSafeCommand
[INFO][02:00:53] Applied 'ShowPatchAction' on 'subcmds/init.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/init.py
|    |++++| /app/subcmds/init.py
|  36|  36| from git_config import GitConfig
|  37|  37| from git_command import git_require, MIN_GIT_VERSION
|  38|  38| 
|    |  39|+
|  39|  40| class Init(InteractiveCommand, MirrorSafeCommand):
|  40|    |-  common = True
|  41|    |-  helpSummary = "Initialize repo in the current directory"
|  42|    |-  helpUsage = """
|    |  41|+    common = True
|    |  42|+    helpSummary = "Initialize repo in the current directory"
|    |  43|+    helpUsage = """
|  43|  44| %prog [options]
|  44|  45| """
|  45|  46|   helpDescription = """
[INFO][02:00:53] Applied 'ShowPatchAction' on 'subcmds/init.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/init.py
|    |++++| /app/subcmds/init.py
|  42|  42|   helpUsage = """
|  43|  43| %prog [options]
|  44|  44| """
|  45|    |-  helpDescription = """
|    |  45|+    helpDescription = """
|  46|  46| The '%prog' command is run once to install and initialize repo.
|  47|  47| The latest repo source code and manifest collection is downloaded
|  48|  48| from the server and is installed in the .repo/ directory in the

[INFO]|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/init.py
|    |++++| /app/subcmds/init.py
|  76|  76| to update the working directory files.
|  77|  77| """
|  78|  78| 
|  79|    |-  def _Options(self, p):
|  80|    |-    # Logging
|  81|    |-    g = p.add_option_group('Logging options')
|  82|    |-    g.add_option('-q', '--quiet',
|  83|    |-                 dest="quiet", action="store_true", default=False,
|  84|    |-                 help="be quiet")
|  85|    |-
|  86|    |-    # Manifest
|  87|    |-    g = p.add_option_group('Manifest options')
|  88|    |-    g.add_option('-u', '--manifest-url',
|  89|    |-                 dest='manifest_url',
|  90|    |-                 help='manifest repository location', metavar='URL')
|  91|    |-    g.add_option('-b', '--manifest-branch',
|  92|    |-                 dest='manifest_branch',
|  93|    |-                 help='manifest branch or revision', metavar='REVISION')
[02:00:53] Applied 'ShowPatchAction' on 'subcmds/init.py' from 'PEP8Bear'.
|  94|    |-    g.add_option('-m', '--manifest-name',
|  95|    |-                 dest='manifest_name', default='default.xml',
|  96|    |-                 help='initial manifest file', metavar='NAME.xml')
|  97|    |-    g.add_option('--mirror',
|  98|    |-                 dest='mirror', action='store_true',
|  99|    |-                 help='create a replica of the remote repositories '
| 100|    |-                      'rather than a client working directory')
| 101|    |-    g.add_option('--reference',
| 102|    |-                 dest='reference',
| 103|    |-                 help='location of mirror directory', metavar='DIR')
| 104|    |-    g.add_option('--depth', type='int', default=None,
| 105|    |-                 dest='depth',
| 106|    |-                 help='create a shallow clone with given depth; see git clone')
| 107|    |-    g.add_option('--archive',
| 108|    |-                 dest='archive', action='store_true',
| 109|    |-                 help='checkout an archive instead of a git repository for '
| 110|    |-                      'each project. See git archive.')
| 111|    |-    g.add_option('-g', '--groups',
| 112|    |-                 dest='groups', default='default',
| 113|    |-                 help='restrict manifest projects to ones with specified '
| 114|    |-                      'group(s) [default|all|G1,G2,G3|G4,-G5,-G6]',
| 115|    |-                 metavar='GROUP')
| 116|    |-    g.add_option('-p', '--platform',
| 117|    |-                 dest='platform', default='auto',
| 118|    |-                 help='restrict manifest projects to ones with a specified '
| 119|    |-                      'platform group [auto|all|none|linux|darwin|...]',
| 120|    |-                 metavar='PLATFORM')
| 121|    |-    g.add_option('--no-clone-bundle',
| 122|    |-                 dest='no_clone_bundle', action='store_true',
| 123|    |-                 help='disable use of /clone.bundle on HTTP/HTTPS')
| 124|    |-
| 125|    |-    # Tool
| 126|    |-    g = p.add_option_group('repo Version options')
| 127|    |-    g.add_option('--repo-url',
| 128|    |-                 dest='repo_url',
| 129|    |-                 help='repo repository location', metavar='URL')
| 130|    |-    g.add_option('--repo-branch',
| 131|    |-                 dest='repo_branch',
| 132|    |-                 help='repo branch or revision', metavar='REVISION')
| 133|    |-    g.add_option('--no-repo-verify',
| 134|    |-                 dest='no_repo_verify', action='store_true',
| 135|    |-                 help='do not verify repo source code')
| 136|    |-
| 137|    |-    # Other
| 138|    |-    g = p.add_option_group('Other options')
| 139|    |-    g.add_option('--config-name',
| 140|    |-                 dest='config_name', action="store_true", default=False,
| 141|    |-                 help='Always prompt for name/e-mail')
| 142|    |-
| 143|    |-  def _RegisteredEnvironmentOptions(self):
| 144|    |-    return {'REPO_MANIFEST_URL': 'manifest_url',
| 145|    |-            'REPO_MIRROR_LOCATION': 'reference'}
| 146|    |-
| 147|    |-  def _SyncManifest(self, opt):
| 148|    |-    m = self.manifest.manifestProject
| 149|    |-    is_new = not m.Exists
| 150|    |-
| 151|    |-    if is_new:
| 152|    |-      if not opt.manifest_url:
| 153|    |-        print('fatal: manifest url (-u) is required.', file=sys.stderr)
| 154|    |-        sys.exit(1)
| 155|    |-
| 156|    |-      if not opt.quiet:
| 157|    |-        print('Get %s' % GitConfig.ForUser().UrlInsteadOf(opt.manifest_url),
| 158|    |-              file=sys.stderr)
| 159|    |-
| 160|    |-      # The manifest project object doesn't keep track of the path on the
| 161|    |-      # server where this git is located, so let's save that here.
| 162|    |-      mirrored_manifest_git = None
| 163|    |-      if opt.reference:
| 164|    |-        manifest_git_path = urllib.parse.urlparse(opt.manifest_url).path[1:]
| 165|    |-        mirrored_manifest_git = os.path.join(opt.reference, manifest_git_path)
| 166|    |-        if not mirrored_manifest_git.endswith(".git"):
| 167|    |-          mirrored_manifest_git += ".git"
| 168|    |-        if not os.path.exists(mirrored_manifest_git):
| 169|    |-          mirrored_manifest_git = os.path.join(opt.reference + '/.repo/manifests.git')
| 170|    |-
| 171|    |-      m._InitGitDir(mirror_git=mirrored_manifest_git)
| 172|    |-
| 173|    |-      if opt.manifest_branch:
| 174|    |-        m.revisionExpr = opt.manifest_branch
| 175|    |-      else:
| 176|    |-        m.revisionExpr = 'refs/heads/master'
| 177|    |-    else:
| 178|    |-      if opt.manifest_branch:
| 179|    |-        m.revisionExpr = opt.manifest_branch
| 180|    |-      else:
| 181|    |-        m.PreSync()
| 182|    |-
| 183|    |-    if opt.manifest_url:
| 184|    |-      r = m.GetRemote(m.remote.name)
| 185|    |-      r.url = opt.manifest_url
| 186|    |-      r.ResetFetch()
| 187|    |-      r.Save()
| 188|    |-
| 189|    |-    groups = re.split(r'[,\s]+', opt.groups)
| 190|    |-    all_platforms = ['linux', 'darwin', 'windows']
| 191|    |-    platformize = lambda x: 'platform-' + x
| 192|    |-    if opt.platform == 'auto':
| 193|    |-      if (not opt.mirror and
| 194|    |-          not m.config.GetString('repo.mirror') == 'true'):
| 195|    |-        groups.append(platformize(platform.system().lower()))
| 196|    |-    elif opt.platform == 'all':
| 197|    |-      groups.extend(map(platformize, all_platforms))
| 198|    |-    elif opt.platform in all_platforms:
| 199|    |-      groups.append(platformize(opt.platform))
| 200|    |-    elif opt.platform != 'none':
| 201|    |-      print('fatal: invalid platform flag', file=sys.stderr)
| 202|    |-      sys.exit(1)
| 203|    |-
| 204|    |-    groups = [x for x in groups if x]
| 205|    |-    groupstr = ','.join(groups)
| 206|    |-    if opt.platform == 'auto' and groupstr == 'default,platform-' + platform.system().lower():
| 207|    |-      groupstr = None
| 208|    |-    m.config.SetString('manifest.groups', groupstr)
| 209|    |-
| 210|    |-    if opt.reference:
| 211|    |-      m.config.SetString('repo.reference', opt.reference)
| 212|    |-
| 213|    |-    if opt.archive:
| 214|    |-      if is_new:
| 215|    |-        m.config.SetString('repo.archive', 'true')
| 216|    |-      else:
| 217|    |-        print('fatal: --archive is only supported when initializing a new '
| 218|    |-              'workspace.', file=sys.stderr)
| 219|    |-        print('Either delete the .repo folder in this workspace, or initialize '
| 220|    |-              'in another location.', file=sys.stderr)
| 221|    |-        sys.exit(1)
| 222|    |-
| 223|    |-    if opt.mirror:
| 224|    |-      if is_new:
| 225|    |-        m.config.SetString('repo.mirror', 'true')
| 226|    |-      else:
| 227|    |-        print('fatal: --mirror is only supported when initializing a new '
| 228|    |-              'workspace.', file=sys.stderr)
| 229|    |-        print('Either delete the .repo folder in this workspace, or initialize '
| 230|    |-              'in another location.', file=sys.stderr)
| 231|    |-        sys.exit(1)
| 232|    |-
| 233|    |-    if not m.Sync_NetworkHalf(is_new=is_new, quiet=opt.quiet,
| 234|    |-        clone_bundle=not opt.no_clone_bundle):
| 235|    |-      r = m.GetRemote(m.remote.name)
| 236|    |-      print('fatal: cannot obtain manifest %s' % r.url, file=sys.stderr)
| 237|    |-
| 238|    |-      # Better delete the manifest git dir if we created it; otherwise next
| 239|    |-      # time (when user fixes problems) we won't go through the "is_new" logic.
| 240|    |-      if is_new:
| 241|    |-        shutil.rmtree(m.gitdir)
| 242|    |-      sys.exit(1)
| 243|    |-
| 244|    |-    if opt.manifest_branch:
| 245|    |-      m.MetaBranchSwitch()
| 246|    |-
| 247|    |-    syncbuf = SyncBuffer(m.config)
| 248|    |-    m.Sync_LocalHalf(syncbuf)
| 249|    |-    syncbuf.Finish()
| 250|    |-
| 251|    |-    if is_new or m.CurrentBranch is None:
| 252|    |-      if not m.StartBranch('default'):
| 253|    |-        print('fatal: cannot create default in manifest', file=sys.stderr)
| 254|    |-        sys.exit(1)
| 255|    |-
| 256|    |-  def _LinkManifest(self, name):
| 257|    |-    if not name:
| 258|    |-      print('fatal: manifest name (-m) is required.', file=sys.stderr)
| 259|    |-      sys.exit(1)
| 260|    |-
| 261|    |-    try:
| 262|    |-      self.manifest.Link(name)
| 263|    |-    except ManifestParseError as e:
| 264|    |-      print("fatal: manifest '%s' not available" % name, file=sys.stderr)
| 265|    |-      print('fatal: %s' % str(e), file=sys.stderr)
| 266|    |-      sys.exit(1)
| 267|    |-
| 268|    |-  def _Prompt(self, prompt, value):
| 269|    |-    sys.stdout.write('%-10s [%s]: ' % (prompt, value))
| 270|    |-    a = sys.stdin.readline().strip()
| 271|    |-    if a == '':
| 272|    |-      return value
| 273|    |-    return a
| 274|    |-
| 275|    |-  def _ShouldConfigureUser(self):
| 276|    |-    gc = self.manifest.globalConfig
| 277|    |-    mp = self.manifest.manifestProject
| 278|    |-
| 279|    |-    # If we don't have local settings, get from global.
| 280|    |-    if not mp.config.Has('user.name') or not mp.config.Has('user.email'):
| 281|    |-      if not gc.Has('user.name') or not gc.Has('user.email'):
| 282|    |-        return True
| 283|    |-
| 284|    |-      mp.config.SetString('user.name', gc.GetString('user.name'))
| 285|    |-      mp.config.SetString('user.email', gc.GetString('user.email'))
| 286|    |-
| 287|    |-    print()
| 288|    |-    print('Your identity is: %s <%s>' % (mp.config.GetString('user.name'),
| 289|    |-                                         mp.config.GetString('user.email')))
| 290|    |-    print('If you want to change this, please re-run \'repo init\' with --config-name')
| 291|    |-    return False
| 292|    |-
| 293|    |-  def _ConfigureUser(self):
| 294|    |-    mp = self.manifest.manifestProject
| 295|    |-
| 296|    |-    while True:
| 297|    |-      print()
| 298|    |-      name  = self._Prompt('Your Name', mp.UserName)
| 299|    |-      email = self._Prompt('Your Email', mp.UserEmail)
| 300|    |-
| 301|    |-      print()
| 302|    |-      print('Your identity is: %s <%s>' % (name, email))
| 303|    |-      sys.stdout.write('is this correct [y/N]? ')
| 304|    |-      a = sys.stdin.readline().strip().lower()
| 305|    |-      if a in ('yes', 'y', 't', 'true'):
| 306|    |-        break
| 307|    |-
| 308|    |-    if name != mp.UserName:
| 309|    |-      mp.config.SetString('user.name', name)
| 310|    |-    if email != mp.UserEmail:
| 311|    |-      mp.config.SetString('user.email', email)
| 312|    |-
| 313|    |-  def _HasColorSet(self, gc):
| 314|    |-    for n in ['ui', 'diff', 'status']:
| 315|    |-      if gc.Has('color.%s' % n):
| 316|    |-        return True
| 317|    |-    return False
| 318|    |-
| 319|    |-  def _ConfigureColor(self):
| 320|    |-    gc = self.manifest.globalConfig
| 321|    |-    if self._HasColorSet(gc):
| 322|    |-      return
| 323|    |-
| 324|    |-    class _Test(Coloring):
| 325|    |-      def __init__(self):
| 326|    |-        Coloring.__init__(self, gc, 'test color display')
| 327|    |-        self._on = True
| 328|    |-    out = _Test()
| 329|    |-
| 330|    |-    print()
| 331|    |-    print("Testing colorized output (for 'repo diff', 'repo status'):")
| 332|    |-
| 333|    |-    for c in ['black', 'red', 'green', 'yellow', 'blue', 'magenta', 'cyan']:
| 334|    |-      out.write(' ')
| 335|    |-      out.printer(fg=c)(' %-6s ', c)
| 336|    |-    out.write(' ')
| 337|    |-    out.printer(fg='white', bg='black')(' %s ' % 'white')
| 338|    |-    out.nl()
| 339|    |-
| 340|    |-    for c in ['bold', 'dim', 'ul', 'reverse']:
| 341|    |-      out.write(' ')
| 342|    |-      out.printer(fg='black', attr=c)(' %-6s ', c)
| 343|    |-    out.nl()
| 344|    |-
| 345|    |-    sys.stdout.write('Enable color display in this user account (y/N)? ')
| 346|    |-    a = sys.stdin.readline().strip().lower()
| 347|    |-    if a in ('y', 'yes', 't', 'true', 'on'):
| 348|    |-      gc.SetString('color.ui', 'auto')
| 349|    |-
| 350|    |-  def _ConfigureDepth(self, opt):
| 351|    |-    """Configure the depth we'll sync down.
| 352|    |-
| 353|    |-    Args:
| 354|    |-      opt: Options from optparse.  We care about opt.depth.
| 355|    |-    """
| 356|    |-    # Opt.depth will be non-None if user actually passed --depth to repo init.
| 357|    |-    if opt.depth is not None:
| 358|    |-      if opt.depth > 0:
| 359|    |-        # Positive values will set the depth.
| 360|    |-        depth = str(opt.depth)
| 361|    |-      else:
| 362|    |-        # Negative numbers will clear the depth; passing None to SetString
| 363|    |-        # will do that.
| 364|    |-        depth = None
| 365|    |-
| 366|    |-      # We store the depth in the main manifest project.
| 367|    |-      self.manifest.manifestProject.config.SetString('repo.depth', depth)
| 368|    |-
| 369|    |-  def _DisplayResult(self):
| 370|    |-    if self.manifest.IsMirror:
| 371|    |-      init_type = 'mirror '
| 372|    |-    else:
| 373|    |-      init_type = ''
| 374|    |-
| 375|    |-    print()
| 376|    |-    print('repo %shas been initialized in %s'
| 377|    |-          % (init_type, self.manifest.topdir))
| 378|    |-
| 379|    |-    current_dir = os.getcwd()
| 380|    |-    if current_dir != self.manifest.topdir:
| 381|    |-      print('If this is not the directory in which you want to initialize '
| 382|    |-            'repo, please run:')
| 383|    |-      print('   rm -r %s/.repo' % self.manifest.topdir)
| 384|    |-      print('and try again.')
| 385|    |-
| 386|    |-  def Execute(self, opt, args):
| 387|    |-    git_require(MIN_GIT_VERSION, fail=True)
| 388|    |-
| 389|    |-    if opt.reference:
| 390|    |-      opt.reference = os.path.expanduser(opt.reference)
| 391|    |-
| 392|    |-    # Check this here, else manifest will be tagged "not new" and init won't be
| 393|    |-    # possible anymore without removing the .repo/manifests directory.
| 394|    |-    if opt.archive and opt.mirror:
| 395|    |-      print('fatal: --mirror and --archive cannot be used together.',
| 396|    |-            file=sys.stderr)
| 397|    |-      sys.exit(1)
| 398|    |-
| 399|    |-    self._SyncManifest(opt)
| 400|    |-    self._LinkManifest(opt.manifest_name)
| 401|    |-
| 402|    |-    if os.isatty(0) and os.isatty(1) and not self.manifest.IsMirror:
| 403|    |-      if opt.config_name or self._ShouldConfigureUser():
| 404|    |-        self._ConfigureUser()
| 405|    |-      self._ConfigureColor()
| 406|    |-
| 407|    |-    self._ConfigureDepth(opt)
| 408|    |-
| 409|    |-    self._DisplayResult()
|    |  79|+    def _Options(self, p):
|    |  80|+        # Logging
|    |  81|+        g = p.add_option_group('Logging options')
|    |  82|+        g.add_option('-q', '--quiet',
|    |  83|+                     dest="quiet", action="store_true", default=False,
|    |  84|+                     help="be quiet")
|    |  85|+
|    |  86|+        # Manifest
|    |  87|+        g = p.add_option_group('Manifest options')
|    |  88|+        g.add_option('-u', '--manifest-url',
|    |  89|+                     dest='manifest_url',
|    |  90|+                     help='manifest repository location', metavar='URL')
|    |  91|+        g.add_option('-b', '--manifest-branch',
|    |  92|+                     dest='manifest_branch',
|    |  93|+                     help='manifest branch or revision', metavar='REVISION')
|    |  94|+        g.add_option('-m', '--manifest-name',
|    |  95|+                     dest='manifest_name', default='default.xml',
|    |  96|+                     help='initial manifest file', metavar='NAME.xml')
|    |  97|+        g.add_option('--mirror',
|    |  98|+                     dest='mirror', action='store_true',
|    |  99|+                     help='create a replica of the remote repositories '
|    | 100|+                          'rather than a client working directory')
|    | 101|+        g.add_option('--reference',
|    | 102|+                     dest='reference',
|    | 103|+                     help='location of mirror directory', metavar='DIR')
|    | 104|+        g.add_option('--depth', type='int', default=None,
|    | 105|+                     dest='depth',
|    | 106|+                     help='create a shallow clone with given depth; see git clone')
|    | 107|+        g.add_option('--archive',
|    | 108|+                     dest='archive', action='store_true',
|    | 109|+                     help='checkout an archive instead of a git repository for '
|    | 110|+                          'each project. See git archive.')
|    | 111|+        g.add_option('-g', '--groups',
|    | 112|+                     dest='groups', default='default',
|    | 113|+                     help='restrict manifest projects to ones with specified '
|    | 114|+                          'group(s) [default|all|G1,G2,G3|G4,-G5,-G6]',
|    | 115|+                     metavar='GROUP')
|    | 116|+        g.add_option('-p', '--platform',
|    | 117|+                     dest='platform', default='auto',
|    | 118|+                     help='restrict manifest projects to ones with a specified '
|    | 119|+                          'platform group [auto|all|none|linux|darwin|...]',
|    | 120|+                     metavar='PLATFORM')
|    | 121|+        g.add_option('--no-clone-bundle',
|    | 122|+                     dest='no_clone_bundle', action='store_true',
|    | 123|+                     help='disable use of /clone.bundle on HTTP/HTTPS')
|    | 124|+
|    | 125|+        # Tool
|    | 126|+        g = p.add_option_group('repo Version options')
|    | 127|+        g.add_option('--repo-url',
|    | 128|+                     dest='repo_url',
|    | 129|+                     help='repo repository location', metavar='URL')
|    | 130|+        g.add_option('--repo-branch',
|    | 131|+                     dest='repo_branch',
|    | 132|+                     help='repo branch or revision', metavar='REVISION')
|    | 133|+        g.add_option('--no-repo-verify',
|    | 134|+                     dest='no_repo_verify', action='store_true',
|    | 135|+                     help='do not verify repo source code')
|    | 136|+
|    | 137|+        # Other
|    | 138|+        g = p.add_option_group('Other options')
|    | 139|+        g.add_option('--config-name',
|    | 140|+                     dest='config_name', action="store_true", default=False,
|    | 141|+                     help='Always prompt for name/e-mail')
|    | 142|+
|    | 143|+    def _RegisteredEnvironmentOptions(self):
|    | 144|+        return {'REPO_MANIFEST_URL': 'manifest_url',
|    | 145|+                'REPO_MIRROR_LOCATION': 'reference'}
|    | 146|+
|    | 147|+    def _SyncManifest(self, opt):
|    | 148|+        m = self.manifest.manifestProject
|    | 149|+        is_new = not m.Exists
|    | 150|+
|    | 151|+        if is_new:
|    | 152|+            if not opt.manifest_url:
|    | 153|+                print('fatal: manifest url (-u) is required.', file=sys.stderr)
|    | 154|+                sys.exit(1)
|    | 155|+
|    | 156|+            if not opt.quiet:
|    | 157|+                print('Get %s' % GitConfig.ForUser().UrlInsteadOf(opt.manifest_url),
|    | 158|+                      file=sys.stderr)
|    | 159|+
|    | 160|+            # The manifest project object doesn't keep track of the path on the
|    | 161|+            # server where this git is located, so let's save that here.
|    | 162|+            mirrored_manifest_git = None
|    | 163|+            if opt.reference:
|    | 164|+                manifest_git_path = urllib.parse.urlparse(
|    | 165|+                    opt.manifest_url).path[1:]
|    | 166|+                mirrored_manifest_git = os.path.join(
|    | 167|+                    opt.reference, manifest_git_path)
|    | 168|+                if not mirrored_manifest_git.endswith(".git"):
|    | 169|+                    mirrored_manifest_git += ".git"
|    | 170|+                if not os.path.exists(mirrored_manifest_git):
|    | 171|+                    mirrored_manifest_git = os.path.join(
|    | 172|+                        opt.reference + '/.repo/manifests.git')
|    | 173|+
|    | 174|+            m._InitGitDir(mirror_git=mirrored_manifest_git)
|    | 175|+
|    | 176|+            if opt.manifest_branch:
|    | 177|+                m.revisionExpr = opt.manifest_branch
|    | 178|+            else:
|    | 179|+                m.revisionExpr = 'refs/heads/master'
|    | 180|+        else:
|    | 181|+            if opt.manifest_branch:
|    | 182|+                m.revisionExpr = opt.manifest_branch
|    | 183|+            else:
|    | 184|+                m.PreSync()
|    | 185|+
|    | 186|+        if opt.manifest_url:
|    | 187|+            r = m.GetRemote(m.remote.name)
|    | 188|+            r.url = opt.manifest_url
|    | 189|+            r.ResetFetch()
|    | 190|+            r.Save()
|    | 191|+
|    | 192|+        groups = re.split(r'[,\s]+', opt.groups)
|    | 193|+        all_platforms = ['linux', 'darwin', 'windows']
|    | 194|+        platformize = lambda x: 'platform-' + x
|    | 195|+        if opt.platform == 'auto':
|    | 196|+            if (not opt.mirror and
|    | 197|+                    not m.config.GetString('repo.mirror') == 'true'):
|    | 198|+                groups.append(platformize(platform.system().lower()))
|    | 199|+        elif opt.platform == 'all':
|    | 200|+            groups.extend(map(platformize, all_platforms))
|    | 201|+        elif opt.platform in all_platforms:
|    | 202|+            groups.append(platformize(opt.platform))
|    | 203|+        elif opt.platform != 'none':
|    | 204|+            print('fatal: invalid platform flag', file=sys.stderr)
|    | 205|+            sys.exit(1)
|    | 206|+
|    | 207|+        groups = [x for x in groups if x]
|    | 208|+        groupstr = ','.join(groups)
|    | 209|+        if opt.platform == 'auto' and groupstr == 'default,platform-' + platform.system().lower():
|    | 210|+            groupstr = None
|    | 211|+        m.config.SetString('manifest.groups', groupstr)
|    | 212|+
|    | 213|+        if opt.reference:
|    | 214|+            m.config.SetString('repo.reference', opt.reference)
|    | 215|+
|    | 216|+        if opt.archive:
|    | 217|+            if is_new:
|    | 218|+                m.config.SetString('repo.archive', 'true')
|    | 219|+            else:
|    | 220|+                print('fatal: --archive is only supported when initializing a new '
|    | 221|+                      'workspace.', file=sys.stderr)
|    | 222|+                print('Either delete the .repo folder in this workspace, or initialize '
|    | 223|+                      'in another location.', file=sys.stderr)
|    | 224|+                sys.exit(1)
|    | 225|+
|    | 226|+        if opt.mirror:
|    | 227|+            if is_new:
|    | 228|+                m.config.SetString('repo.mirror', 'true')
|    | 229|+            else:
|    | 230|+                print('fatal: --mirror is only supported when initializing a new '
|    | 231|+                      'workspace.', file=sys.stderr)
|    | 232|+                print('Either delete the .repo folder in this workspace, or initialize '
|    | 233|+                      'in another location.', file=sys.stderr)
|    | 234|+                sys.exit(1)
|    | 235|+
|    | 236|+        if not m.Sync_NetworkHalf(is_new=is_new, quiet=opt.quiet,
|    | 237|+                                  clone_bundle=not opt.no_clone_bundle):
|    | 238|+            r = m.GetRemote(m.remote.name)
|    | 239|+            print('fatal: cannot obtain manifest %s' % r.url, file=sys.stderr)
|    | 240|+
|    | 241|+            # Better delete the manifest git dir if we created it; otherwise next
|    | 242|+            # time (when user fixes problems) we won't go through the "is_new"
|    | 243|+            # logic.
|    | 244|+            if is_new:
|    | 245|+                shutil.rmtree(m.gitdir)
|    | 246|+            sys.exit(1)
|    | 247|+
|    | 248|+        if opt.manifest_branch:
|    | 249|+            m.MetaBranchSwitch()
|    | 250|+
|    | 251|+        syncbuf = SyncBuffer(m.config)
|    | 252|+        m.Sync_LocalHalf(syncbuf)
|    | 253|+        syncbuf.Finish()
|    | 254|+
|    | 255|+        if is_new or m.CurrentBranch is None:
|    | 256|+            if not m.StartBranch('default'):
|    | 257|+                print('fatal: cannot create default in manifest', file=sys.stderr)
|    | 258|+                sys.exit(1)
|    | 259|+
|    | 260|+    def _LinkManifest(self, name):
|    | 261|+        if not name:
|    | 262|+            print('fatal: manifest name (-m) is required.', file=sys.stderr)
|    | 263|+            sys.exit(1)
|    | 264|+
|    | 265|+        try:
|    | 266|+            self.manifest.Link(name)
|    | 267|+        except ManifestParseError as e:
|    | 268|+            print("fatal: manifest '%s' not available" % name, file=sys.stderr)
|    | 269|+            print('fatal: %s' % str(e), file=sys.stderr)
|    | 270|+            sys.exit(1)
|    | 271|+
|    | 272|+    def _Prompt(self, prompt, value):
|    | 273|+        sys.stdout.write('%-10s [%s]: ' % (prompt, value))
|    | 274|+        a = sys.stdin.readline().strip()
|    | 275|+        if a == '':
|    | 276|+            return value
|    | 277|+        return a
|    | 278|+
|    | 279|+    def _ShouldConfigureUser(self):
|    | 280|+        gc = self.manifest.globalConfig
|    | 281|+        mp = self.manifest.manifestProject
|    | 282|+
|    | 283|+        # If we don't have local settings, get from global.
|    | 284|+        if not mp.config.Has('user.name') or not mp.config.Has('user.email'):
|    | 285|+            if not gc.Has('user.name') or not gc.Has('user.email'):
|    | 286|+                return True
|    | 287|+
|    | 288|+            mp.config.SetString('user.name', gc.GetString('user.name'))
|    | 289|+            mp.config.SetString('user.email', gc.GetString('user.email'))
|    | 290|+
|    | 291|+        print()
|    | 292|+        print('Your identity is: %s <%s>' % (mp.config.GetString('user.name'),
|    | 293|+                                             mp.config.GetString('user.email')))
|    | 294|+        print('If you want to change this, please re-run \'repo init\' with --config-name')
|    | 295|+        return False
|    | 296|+
|    | 297|+    def _ConfigureUser(self):
|    | 298|+        mp = self.manifest.manifestProject
|    | 299|+
|    | 300|+        while True:
|    | 301|+            print()
|    | 302|+            name = self._Prompt('Your Name', mp.UserName)
|    | 303|+            email = self._Prompt('Your Email', mp.UserEmail)
|    | 304|+
|    | 305|+            print()
|    | 306|+            print('Your identity is: %s <%s>' % (name, email))
|    | 307|+            sys.stdout.write('is this correct [y/N]? ')
|    | 308|+            a = sys.stdin.readline().strip().lower()
|    | 309|+            if a in ('yes', 'y', 't', 'true'):
|    | 310|+                break
|    | 311|+
|    | 312|+        if name != mp.UserName:
|    | 313|+            mp.config.SetString('user.name', name)
|    | 314|+        if email != mp.UserEmail:
|    | 315|+            mp.config.SetString('user.email', email)
|    | 316|+
|    | 317|+    def _HasColorSet(self, gc):
|    | 318|+        for n in ['ui', 'diff', 'status']:
|    | 319|+            if gc.Has('color.%s' % n):
|    | 320|+                return True
|    | 321|+        return False
|    | 322|+
|    | 323|+    def _ConfigureColor(self):
|    | 324|+        gc = self.manifest.globalConfig
|    | 325|+        if self._HasColorSet(gc):
|    | 326|+            return
|    | 327|+
|    | 328|+        class _Test(Coloring):
|    | 329|+
|    | 330|+            def __init__(self):
|    | 331|+                Coloring.__init__(self, gc, 'test color display')
|    | 332|+                self._on = True
|    | 333|+        out = _Test()
|    | 334|+
|    | 335|+        print()
|    | 336|+        print("Testing colorized output (for 'repo diff', 'repo status'):")
|    | 337|+
|    | 338|+        for c in ['black', 'red', 'green', 'yellow', 'blue', 'magenta', 'cyan']:
|    | 339|+            out.write(' ')
|    | 340|+            out.printer(fg=c)(' %-6s ', c)
|    | 341|+        out.write(' ')
|    | 342|+        out.printer(fg='white', bg='black')(' %s ' % 'white')
|    | 343|+        out.nl()
|    | 344|+
|    | 345|+        for c in ['bold', 'dim', 'ul', 'reverse']:
|    | 346|+            out.write(' ')
|    | 347|+            out.printer(fg='black', attr=c)(' %-6s ', c)
|    | 348|+        out.nl()
|    | 349|+
|    | 350|+        sys.stdout.write('Enable color display in this user account (y/N)? ')
|    | 351|+        a = sys.stdin.readline().strip().lower()
|    | 352|+        if a in ('y', 'yes', 't', 'true', 'on'):
|    | 353|+            gc.SetString('color.ui', 'auto')
|    | 354|+
|    | 355|+    def _ConfigureDepth(self, opt):
|    | 356|+        """Configure the depth we'll sync down.
|    | 357|+
|    | 358|+        Args:
|    | 359|+          opt: Options from optparse.  We care about opt.depth.
|    | 360|+        """
|    | 361|+        # Opt.depth will be non-None if user actually passed --depth to repo
|    | 362|+        # init.
|    | 363|+        if opt.depth is not None:
|    | 364|+            if opt.depth > 0:
|    | 365|+                # Positive values will set the depth.
|    | 366|+                depth = str(opt.depth)
|    | 367|+            else:
|    | 368|+                # Negative numbers will clear the depth; passing None to SetString
|    | 369|+                # will do that.
|    | 370|+                depth = None
|    | 371|+
|    | 372|+            # We store the depth in the main manifest project.
|    | 373|+            self.manifest.manifestProject.config.SetString('repo.depth', depth)
|    | 374|+
|    | 375|+    def _DisplayResult(self):
|    | 376|+        if self.manifest.IsMirror:
|    | 377|+            init_type = 'mirror '
|    | 378|+        else:
|    | 379|+            init_type = ''
|    | 380|+
|    | 381|+        print()
|    | 382|+        print('repo %shas been initialized in %s'
|    | 383|+              % (init_type, self.manifest.topdir))
|    | 384|+
|    | 385|+        current_dir = os.getcwd()
|    | 386|+        if current_dir != self.manifest.topdir:
|    | 387|+            print('If this is not the directory in which you want to initialize '
|    | 388|+                  'repo, please run:')
|    | 389|+            print('   rm -r %s/.repo' % self.manifest.topdir)
|    | 390|+            print('and try again.')
|    | 391|+
|    | 392|+    def Execute(self, opt, args):
|    | 393|+        git_require(MIN_GIT_VERSION, fail=True)
|    | 394|+
|    | 395|+        if opt.reference:
|    | 396|+            opt.reference = os.path.expanduser(opt.reference)
|    | 397|+
|    | 398|+        # Check this here, else manifest will be tagged "not new" and init won't be
|    | 399|+        # possible anymore without removing the .repo/manifests directory.
|    | 400|+        if opt.archive and opt.mirror:
|    | 401|+            print('fatal: --mirror and --archive cannot be used together.',
|    | 402|+                  file=sys.stderr)
|    | 403|+            sys.exit(1)
|    | 404|+
|    | 405|+        self._SyncManifest(opt)
|    | 406|+        self._LinkManifest(opt.manifest_name)
|    | 407|+
|    | 408|+        if os.isatty(0) and os.isatty(1) and not self.manifest.IsMirror:
|    | 409|+            if opt.config_name or self._ShouldConfigureUser():
|    | 410|+                self._ConfigureUser()
|    | 411|+            self._ConfigureColor()
|    | 412|+
|    | 413|+        self._ConfigureDepth(opt)
|    | 414|+
|    | 415|+        self._DisplayResult()
[INFO][02:00:54] Applied 'ShowPatchAction' on 'subcmds/init.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/checkout.py
|    |++++| /app/subcmds/checkout.py
|  18|  18| from command import Command
|  19|  19| from progress import Progress
|  20|  20| 
|    |  21|+
|  21|  22| class Checkout(Command):
|  22|    |-  common = True
|  23|    |-  helpSummary = "Checkout a branch for development"
|  24|    |-  helpUsage = """
|    |  23|+    common = True
|    |  24|+    helpSummary = "Checkout a branch for development"
|    |  25|+    helpUsage = """
|  25|  26| %prog <branchname> [<project>...]
|  26|  27| """
|  27|  28|   helpDescription = """
[INFO][02:00:54] Applied 'ShowPatchAction' on 'subcmds/checkout.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/checkout.py
|    |++++| /app/subcmds/checkout.py
|  24|  24|   helpUsage = """
|  25|  25| %prog <branchname> [<project>...]
|  26|  26| """
|  27|    |-  helpDescription = """
|    |  27|+    helpDescription = """
|  28|  28| The '%prog' command checks out an existing branch that was previously
|  29|  29| created by 'repo start'.
|  30|  30| 

[INFO][02:00:54] Applied 'ShowPatchAction' on 'subcmds/checkout.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/checkout.py
|    |++++| /app/subcmds/checkout.py
|  33|  33|   repo forall [<project>...] -c git checkout <branchname>
|  34|  34| """
|  35|  35| 
|  36|    |-  def Execute(self, opt, args):
|  37|    |-    if not args:
|  38|    |-      self.Usage()
|    |  36|+    def Execute(self, opt, args):
|    |  37|+        if not args:
|    |  38|+            self.Usage()
|  39|  39| 
|  40|    |-    nb = args[0]
|  41|    |-    err = []
|  42|    |-    success = []
|  43|    |-    all_projects = self.GetProjects(args[1:])
|    |  40|+        nb = args[0]
|    |  41|+        err = []
|    |  42|+        success = []
|    |  43|+        all_projects = self.GetProjects(args[1:])
|  44|  44| 
|  45|    |-    pm = Progress('Checkout %s' % nb, len(all_projects))
|  46|    |-    for project in all_projects:
|  47|    |-      pm.update()
|    |  45|+        pm = Progress('Checkout %s' % nb, len(all_projects))
|    |  46|+        for project in all_projects:
|    |  47|+            pm.update()
|  48|  48| 
|  49|    |-      status = project.CheckoutBranch(nb)
|  50|    |-      if status is not None:
|  51|    |-        if status:
|  52|    |-          success.append(project)
|  53|    |-        else:
|  54|    |-          err.append(project)
|  55|    |-    pm.end()
|    |  49|+            status = project.CheckoutBranch(nb)
|    |  50|+            if status is not None:
|    |  51|+                if status:
|    |  52|+                    success.append(project)
|    |  53|+                else:
|    |  54|+                    err.append(project)
|    |  55|+        pm.end()
|  56|  56| 
|  57|    |-    if err:
|  58|    |-      for p in err:
|  59|    |-        print("error: %s/: cannot checkout %s" % (p.relpath, nb),
|  60|    |-              file=sys.stderr)
|  61|    |-      sys.exit(1)
|  62|    |-    elif not success:
|  63|    |-      print('error: no project has branch %s' % nb, file=sys.stderr)
|  64|    |-      sys.exit(1)
|    |  57|+        if err:
|    |  58|+            for p in err:
|    |  59|+                print("error: %s/: cannot checkout %s" % (p.relpath, nb),
|    |  60|+                      file=sys.stderr)
|    |  61|+            sys.exit(1)
|    |  62|+        elif not success:
|    |  63|+            print('error: no project has branch %s' % nb, file=sys.stderr)
|    |  64|+            sys.exit(1)
[INFO][02:00:54] Applied 'ShowPatchAction' on 'subcmds/checkout.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/grep.py
|    |++++| /app/subcmds/grep.py
|  19|  19| from command import PagedCommand
|  20|  20| from git_command import git_require, GitCommand
|  21|  21| 
|    |  22|+
|  22|  23| class GrepColoring(Coloring):
|  23|    |-  def __init__(self, config):
|  24|    |-    Coloring.__init__(self, config, 'grep')
|  25|    |-    self.project = self.printer('project', attr='bold')
|    |  24|+
|    |  25|+    def __init__(self, config):
|    |  26|+        Coloring.__init__(self, config, 'grep')
|    |  27|+        self.project = self.printer('project', attr='bold')
|    |  28|+
|  26|  29| 
|  27|  30| class Grep(PagedCommand):
|  28|  31|   common = True
[INFO][02:00:54] Applied 'ShowPatchAction' on 'subcmds/grep.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/grep.py
|    |++++| /app/subcmds/grep.py
|  25|  25|     self.project = self.printer('project', attr='bold')
|  26|  26| 
|  27|  27| class Grep(PagedCommand):
|  28|    |-  common = True
|  29|    |-  helpSummary = "Print lines matching a pattern"
|  30|    |-  helpUsage = """
|    |  28|+    common = True
|    |  29|+    helpSummary = "Print lines matching a pattern"
|    |  30|+    helpUsage = """
|  31|  31| %prog {pattern | -e pattern} [<project>...]
|  32|  32| """
|  33|  33|   helpDescription = """

[INFO]|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/grep.py
|    |++++| /app/subcmds/grep.py
|  30|  30|   helpUsage = """
|  31|  31| %prog {pattern | -e pattern} [<project>...]
|  32|  32| """
|  33|    |-  helpDescription = """
|    |  33|+    helpDescription = """
|  34|  34| Search for the specified patterns in all project files.
|  35|  35| 
|  36|  36| Boolean Options
[02:00:54] Applied 'ShowPatchAction' on 'subcmds/grep.py' from 'PEP8Bear'.
[INFO][02:00:54] Applied 'ShowPatchAction' on 'subcmds/grep.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/grep.py
|    |++++| /app/subcmds/grep.py
|  61|  61| 
|  62|  62| """
|  63|  63| 
|  64|    |-  def _Options(self, p):
|  65|    |-    def carry(option,
|  66|    |-              opt_str,
|  67|    |-              value,
|  68|    |-              parser):
|  69|    |-      pt = getattr(parser.values, 'cmd_argv', None)
|  70|    |-      if pt is None:
|  71|    |-        pt = []
|  72|    |-        setattr(parser.values, 'cmd_argv', pt)
|  73|    |-
|  74|    |-      if opt_str == '-(':
|  75|    |-        pt.append('(')
|  76|    |-      elif opt_str == '-)':
|  77|    |-        pt.append(')')
|  78|    |-      else:
|  79|    |-        pt.append(opt_str)
|  80|    |-
|  81|    |-      if value is not None:
|  82|    |-        pt.append(value)
|  83|    |-
|  84|    |-    g = p.add_option_group('Sources')
|  85|    |-    g.add_option('--cached',
|  86|    |-                 action='callback', callback=carry,
|  87|    |-                 help='Search the index, instead of the work tree')
|  88|    |-    g.add_option('-r', '--revision',
|  89|    |-                 dest='revision', action='append', metavar='TREEish',
|  90|    |-                 help='Search TREEish, instead of the work tree')
|  91|    |-
|  92|    |-    g = p.add_option_group('Pattern')
|  93|    |-    g.add_option('-e',
|  94|    |-                 action='callback', callback=carry,
|  95|    |-                 metavar='PATTERN', type='str',
|  96|    |-                 help='Pattern to search for')
|  97|    |-    g.add_option('-i', '--ignore-case',
|  98|    |-                 action='callback', callback=carry,
|  99|    |-                 help='Ignore case differences')
| 100|    |-    g.add_option('-a', '--text',
| 101|    |-                 action='callback', callback=carry,
| 102|    |-                 help="Process binary files as if they were text")
| 103|    |-    g.add_option('-I',
| 104|    |-                 action='callback', callback=carry,
| 105|    |-                 help="Don't match the pattern in binary files")
| 106|    |-    g.add_option('-w', '--word-regexp',
| 107|    |-                 action='callback', callback=carry,
| 108|    |-                 help='Match the pattern only at word boundaries')
| 109|    |-    g.add_option('-v', '--invert-match',
| 110|    |-                 action='callback', callback=carry,
| 111|    |-                 help='Select non-matching lines')
| 112|    |-    g.add_option('-G', '--basic-regexp',
| 113|    |-                 action='callback', callback=carry,
| 114|    |-                 help='Use POSIX basic regexp for patterns (default)')
| 115|    |-    g.add_option('-E', '--extended-regexp',
| 116|    |-                 action='callback', callback=carry,
| 117|    |-                 help='Use POSIX extended regexp for patterns')
| 118|    |-    g.add_option('-F', '--fixed-strings',
| 119|    |-                 action='callback', callback=carry,
| 120|    |-                 help='Use fixed strings (not regexp) for pattern')
| 121|    |-
| 122|    |-    g = p.add_option_group('Pattern Grouping')
| 123|    |-    g.add_option('--all-match',
| 124|    |-                 action='callback', callback=carry,
| 125|    |-                 help='Limit match to lines that have all patterns')
| 126|    |-    g.add_option('--and', '--or', '--not',
| 127|    |-                 action='callback', callback=carry,
| 128|    |-                 help='Boolean operators to combine patterns')
| 129|    |-    g.add_option('-(', '-)',
| 130|    |-                 action='callback', callback=carry,
| 131|    |-                 help='Boolean operator grouping')
| 132|    |-
| 133|    |-    g = p.add_option_group('Output')
| 134|    |-    g.add_option('-n',
| 135|    |-                 action='callback', callback=carry,
| 136|    |-                 help='Prefix the line number to matching lines')
| 137|    |-    g.add_option('-C',
| 138|    |-                 action='callback', callback=carry,
| 139|    |-                 metavar='CONTEXT', type='str',
| 140|    |-                 help='Show CONTEXT lines around match')
| 141|    |-    g.add_option('-B',
| 142|    |-                 action='callback', callback=carry,
| 143|    |-                 metavar='CONTEXT', type='str',
| 144|    |-                 help='Show CONTEXT lines before match')
| 145|    |-    g.add_option('-A',
| 146|    |-                 action='callback', callback=carry,
| 147|    |-                 metavar='CONTEXT', type='str',
| 148|    |-                 help='Show CONTEXT lines after match')
| 149|    |-    g.add_option('-l', '--name-only', '--files-with-matches',
| 150|    |-                 action='callback', callback=carry,
| 151|    |-                 help='Show only file names containing matching lines')
| 152|    |-    g.add_option('-L', '--files-without-match',
| 153|    |-                 action='callback', callback=carry,
| 154|    |-                 help='Show only file names not containing matching lines')
| 155|    |-
| 156|    |-
| 157|    |-  def Execute(self, opt, args):
| 158|    |-    out = GrepColoring(self.manifest.manifestProject.config)
| 159|    |-
| 160|    |-    cmd_argv = ['grep']
| 161|    |-    if out.is_on and git_require((1, 6, 3)):
| 162|    |-      cmd_argv.append('--color')
| 163|    |-    cmd_argv.extend(getattr(opt, 'cmd_argv', []))
| 164|    |-
| 165|    |-    if '-e' not in cmd_argv:
| 166|    |-      if not args:
| 167|    |-        self.Usage()
| 168|    |-      cmd_argv.append('-e')
| 169|    |-      cmd_argv.append(args[0])
| 170|    |-      args = args[1:]
| 171|    |-
| 172|    |-    projects = self.GetProjects(args)
| 173|    |-
| 174|    |-    full_name = False
| 175|    |-    if len(projects) > 1:
| 176|    |-      cmd_argv.append('--full-name')
| 177|    |-      full_name = True
| 178|    |-
| 179|    |-    have_rev = False
| 180|    |-    if opt.revision:
| 181|    |-      if '--cached' in cmd_argv:
| 182|    |-        print('fatal: cannot combine --cached and --revision', file=sys.stderr)
| 183|    |-        sys.exit(1)
| 184|    |-      have_rev = True
| 185|    |-      cmd_argv.extend(opt.revision)
| 186|    |-    cmd_argv.append('--')
| 187|    |-
| 188|    |-    bad_rev = False
| 189|    |-    have_match = False
| 190|    |-
| 191|    |-    for project in projects:
| 192|    |-      p = GitCommand(project,
| 193|    |-                     cmd_argv,
| 194|    |-                     bare = False,
| 195|    |-                     capture_stdout = True,
| 196|    |-                     capture_stderr = True)
| 197|    |-      if p.Wait() != 0:
| 198|    |-        # no results
| 199|    |-        #
| 200|    |-        if p.stderr:
| 201|    |-          if have_rev and 'fatal: ambiguous argument' in p.stderr:
| 202|    |-            bad_rev = True
| 203|    |-          else:
| 204|    |-            out.project('--- project %s ---' % project.relpath)
| 205|    |-            out.nl()
| 206|    |-            out.write("%s", p.stderr)
| 207|    |-            out.nl()
| 208|    |-        continue
| 209|    |-      have_match = True
| 210|    |-
| 211|    |-      # We cut the last element, to avoid a blank line.
| 212|    |-      #
| 213|    |-      r = p.stdout.split('\n')
| 214|    |-      r = r[0:-1]
| 215|    |-
| 216|    |-      if have_rev and full_name:
| 217|    |-        for line in r:
| 218|    |-          rev, line = line.split(':', 1)
| 219|    |-          out.write("%s", rev)
| 220|    |-          out.write(':')
| 221|    |-          out.project(project.relpath)
| 222|    |-          out.write('/')
| 223|    |-          out.write("%s", line)
| 224|    |-          out.nl()
| 225|    |-      elif full_name:
| 226|    |-        for line in r:
| 227|    |-          out.project(project.relpath)
| 228|    |-          out.write('/')
| 229|    |-          out.write("%s", line)
| 230|    |-          out.nl()
| 231|    |-      else:
| 232|    |-        for line in r:
| 233|    |-          print(line)
| 234|    |-
| 235|    |-    if have_match:
| 236|    |-      sys.exit(0)
| 237|    |-    elif have_rev and bad_rev:
| 238|    |-      for r in opt.revision:
| 239|    |-        print("error: can't search revision %s" % r, file=sys.stderr)
| 240|    |-      sys.exit(1)
| 241|    |-    else:
| 242|    |-      sys.exit(1)
|    |  64|+    def _Options(self, p):
|    |  65|+        def carry(option,
|    |  66|+                  opt_str,
|    |  67|+                  value,
|    |  68|+                  parser):
|    |  69|+            pt = getattr(parser.values, 'cmd_argv', None)
|    |  70|+            if pt is None:
|    |  71|+                pt = []
|    |  72|+                setattr(parser.values, 'cmd_argv', pt)
|    |  73|+
|    |  74|+            if opt_str == '-(':
|    |  75|+                pt.append('(')
|    |  76|+            elif opt_str == '-)':
|    |  77|+                pt.append(')')
|    |  78|+            else:
|    |  79|+                pt.append(opt_str)
|    |  80|+
|    |  81|+            if value is not None:
|    |  82|+                pt.append(value)
|    |  83|+
|    |  84|+        g = p.add_option_group('Sources')
|    |  85|+        g.add_option('--cached',
|    |  86|+                     action='callback', callback=carry,
|    |  87|+                     help='Search the index, instead of the work tree')
|    |  88|+        g.add_option('-r', '--revision',
|    |  89|+                     dest='revision', action='append', metavar='TREEish',
|    |  90|+                     help='Search TREEish, instead of the work tree')
|    |  91|+
|    |  92|+        g = p.add_option_group('Pattern')
|    |  93|+        g.add_option('-e',
|    |  94|+                     action='callback', callback=carry,
|    |  95|+                     metavar='PATTERN', type='str',
|    |  96|+                     help='Pattern to search for')
|    |  97|+        g.add_option('-i', '--ignore-case',
|    |  98|+                     action='callback', callback=carry,
|    |  99|+                     help='Ignore case differences')
|    | 100|+        g.add_option('-a', '--text',
|    | 101|+                     action='callback', callback=carry,
|    | 102|+                     help="Process binary files as if they were text")
|    | 103|+        g.add_option('-I',
|    | 104|+                     action='callback', callback=carry,
|    | 105|+                     help="Don't match the pattern in binary files")
|    | 106|+        g.add_option('-w', '--word-regexp',
|    | 107|+                     action='callback', callback=carry,
|    | 108|+                     help='Match the pattern only at word boundaries')
|    | 109|+        g.add_option('-v', '--invert-match',
|    | 110|+                     action='callback', callback=carry,
|    | 111|+                     help='Select non-matching lines')
|    | 112|+        g.add_option('-G', '--basic-regexp',
|    | 113|+                     action='callback', callback=carry,
|    | 114|+                     help='Use POSIX basic regexp for patterns (default)')
|    | 115|+        g.add_option('-E', '--extended-regexp',
|    | 116|+                     action='callback', callback=carry,
|    | 117|+                     help='Use POSIX extended regexp for patterns')
|    | 118|+        g.add_option('-F', '--fixed-strings',
|    | 119|+                     action='callback', callback=carry,
|    | 120|+                     help='Use fixed strings (not regexp) for pattern')
|    | 121|+
|    | 122|+        g = p.add_option_group('Pattern Grouping')
|    | 123|+        g.add_option('--all-match',
|    | 124|+                     action='callback', callback=carry,
|    | 125|+                     help='Limit match to lines that have all patterns')
|    | 126|+        g.add_option('--and', '--or', '--not',
|    | 127|+                     action='callback', callback=carry,
|    | 128|+                     help='Boolean operators to combine patterns')
|    | 129|+        g.add_option('-(', '-)',
|    | 130|+                     action='callback', callback=carry,
|    | 131|+                     help='Boolean operator grouping')
|    | 132|+
|    | 133|+        g = p.add_option_group('Output')
|    | 134|+        g.add_option('-n',
|    | 135|+                     action='callback', callback=carry,
|    | 136|+                     help='Prefix the line number to matching lines')
|    | 137|+        g.add_option('-C',
|    | 138|+                     action='callback', callback=carry,
|    | 139|+                     metavar='CONTEXT', type='str',
|    | 140|+                     help='Show CONTEXT lines around match')
|    | 141|+        g.add_option('-B',
|    | 142|+                     action='callback', callback=carry,
|    | 143|+                     metavar='CONTEXT', type='str',
|    | 144|+                     help='Show CONTEXT lines before match')
|    | 145|+        g.add_option('-A',
|    | 146|+                     action='callback', callback=carry,
|    | 147|+                     metavar='CONTEXT', type='str',
|    | 148|+                     help='Show CONTEXT lines after match')
|    | 149|+        g.add_option('-l', '--name-only', '--files-with-matches',
|    | 150|+                     action='callback', callback=carry,
|    | 151|+                     help='Show only file names containing matching lines')
|    | 152|+        g.add_option('-L', '--files-without-match',
|    | 153|+                     action='callback', callback=carry,
|    | 154|+                     help='Show only file names not containing matching lines')
|    | 155|+
|    | 156|+    def Execute(self, opt, args):
|    | 157|+        out = GrepColoring(self.manifest.manifestProject.config)
|    | 158|+
|    | 159|+        cmd_argv = ['grep']
|    | 160|+        if out.is_on and git_require((1, 6, 3)):
|    | 161|+            cmd_argv.append('--color')
|    | 162|+        cmd_argv.extend(getattr(opt, 'cmd_argv', []))
|    | 163|+
|    | 164|+        if '-e' not in cmd_argv:
|    | 165|+            if not args:
|    | 166|+                self.Usage()
|    | 167|+            cmd_argv.append('-e')
|    | 168|+            cmd_argv.append(args[0])
|    | 169|+            args = args[1:]
|    | 170|+
|    | 171|+        projects = self.GetProjects(args)
|    | 172|+
|    | 173|+        full_name = False
|    | 174|+        if len(projects) > 1:
|    | 175|+            cmd_argv.append('--full-name')
|    | 176|+            full_name = True
|    | 177|+
|    | 178|+        have_rev = False
|    | 179|+        if opt.revision:
|    | 180|+            if '--cached' in cmd_argv:
|    | 181|+                print('fatal: cannot combine --cached and --revision',
|    | 182|+                      file=sys.stderr)
|    | 183|+                sys.exit(1)
|    | 184|+            have_rev = True
|    | 185|+            cmd_argv.extend(opt.revision)
|    | 186|+        cmd_argv.append('--')
|    | 187|+
|    | 188|+        bad_rev = False
|    | 189|+        have_match = False
|    | 190|+
|    | 191|+        for project in projects:
|    | 192|+            p = GitCommand(project,
|    | 193|+                           cmd_argv,
|    | 194|+                           bare=False,
|    | 195|+                           capture_stdout=True,
|    | 196|+                           capture_stderr=True)
|    | 197|+            if p.Wait() != 0:
|    | 198|+                # no results
|    | 199|+                #
|    | 200|+                if p.stderr:
|    | 201|+                    if have_rev and 'fatal: ambiguous argument' in p.stderr:
|    | 202|+                        bad_rev = True
|    | 203|+                    else:
|    | 204|+                        out.project('--- project %s ---' % project.relpath)
|    | 205|+                        out.nl()
|    | 206|+                        out.write("%s", p.stderr)
|    | 207|+                        out.nl()
|    | 208|+                continue
|    | 209|+            have_match = True
|    | 210|+
|    | 211|+            # We cut the last element, to avoid a blank line.
|    | 212|+            #
|    | 213|+            r = p.stdout.split('\n')
|    | 214|+            r = r[0:-1]
|    | 215|+
|    | 216|+            if have_rev and full_name:
|    | 217|+                for line in r:
|    | 218|+                    rev, line = line.split(':', 1)
|    | 219|+                    out.write("%s", rev)
|    | 220|+                    out.write(':')
|    | 221|+                    out.project(project.relpath)
|    | 222|+                    out.write('/')
|    | 223|+                    out.write("%s", line)
|    | 224|+                    out.nl()
|    | 225|+            elif full_name:
|    | 226|+                for line in r:
|    | 227|+                    out.project(project.relpath)
|    | 228|+                    out.write('/')
|    | 229|+                    out.write("%s", line)
|    | 230|+                    out.nl()
|    | 231|+            else:
|    | 232|+                for line in r:
|    | 233|+                    print(line)
|    | 234|+
|    | 235|+        if have_match:
|    | 236|+            sys.exit(0)
|    | 237|+        elif have_rev and bad_rev:
|    | 238|+            for r in opt.revision:
|    | 239|+                print("error: can't search revision %s" % r, file=sys.stderr)
|    | 240|+            sys.exit(1)
|    | 241|+        else:
|    | 242|+            sys.exit(1)
[INFO][02:00:54] Applied 'ShowPatchAction' on 'subcmds/grep.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/__init__.py
|    |++++| /app/subcmds/__init__.py
|  19|  19| 
|  20|  20| my_dir = os.path.dirname(__file__)
|  21|  21| for py in os.listdir(my_dir):
|  22|    |-  if py == '__init__.py':
|  23|    |-    continue
|    |  22|+    if py == '__init__.py':
|    |  23|+        continue
|  24|  24| 
|  25|    |-  if py.endswith('.py'):
|  26|    |-    name = py[:-3]
|    |  25|+    if py.endswith('.py'):
|    |  26|+        name = py[:-3]
|  27|  27| 
|  28|    |-    clsn = name.capitalize()
|  29|    |-    while clsn.find('_') > 0:
|  30|    |-      h = clsn.index('_')
|  31|    |-      clsn = clsn[0:h] + clsn[h + 1:].capitalize()
|    |  28|+        clsn = name.capitalize()
|    |  29|+        while clsn.find('_') > 0:
|    |  30|+            h = clsn.index('_')
|    |  31|+            clsn = clsn[0:h] + clsn[h + 1:].capitalize()
|  32|  32| 
|  33|    |-    mod = __import__(__name__,
|  34|    |-                     globals(),
|  35|    |-                     locals(),
|  36|    |-                     ['%s' % name])
|  37|    |-    mod = getattr(mod, name)
|  38|    |-    try:
|  39|    |-      cmd = getattr(mod, clsn)()
|  40|    |-    except AttributeError:
|  41|    |-      raise SyntaxError('%s/%s does not define class %s' % (
|  42|    |-                         __name__, py, clsn))
|    |  33|+        mod = __import__(__name__,
|    |  34|+                         globals(),
|    |  35|+                         locals(),
|    |  36|+                         ['%s' % name])
|    |  37|+        mod = getattr(mod, name)
|    |  38|+        try:
|    |  39|+            cmd = getattr(mod, clsn)()
|    |  40|+        except AttributeError:
|    |  41|+            raise SyntaxError('%s/%s does not define class %s' % (
|    |  42|+                               __name__, py, clsn))
|  43|  43| 
|  44|    |-    name = name.replace('_', '-')
|  45|    |-    cmd.NAME = name
|  46|    |-    all_commands[name] = cmd
|    |  44|+        name = name.replace('_', '-')
|    |  45|+        cmd.NAME = name
|    |  46|+        all_commands[name] = cmd
|  47|  47| 
|  48|  48| if 'help' in all_commands:
|  49|  49|   all_commands['help'].commands = all_commands
[INFO][02:00:54] Applied 'ShowPatchAction' on 'subcmds/__init__.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/subcmds/__init__.py
|    |++++| /app/subcmds/__init__.py
|  46|  46|     all_commands[name] = cmd
|  47|  47| 
|  48|  48| if 'help' in all_commands:
|  49|    |-  all_commands['help'].commands = all_commands
|    |  49|+    all_commands['help'].commands = all_commands
[INFO][02:00:54] Applied 'ShowPatchAction' on 'subcmds/__init__.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/color.py
|    |++++| /app/color.py
|  40|  40| 
|  41|  41| 
|  42|  42| def is_color(s):
|  43|    |-  return s in COLORS
|    |  43|+    return s in COLORS
|  44|  44| 
|  45|  45| 
|  46|  46| def is_attr(s):
[INFO][02:00:54] Applied 'ShowPatchAction' on 'color.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/color.py
|    |++++| /app/color.py
|  44|  44| 
|  45|  45| 
|  46|  46| def is_attr(s):
|  47|    |-  return s in ATTRS
|    |  47|+    return s in ATTRS
|  48|  48| 
|  49|  49| 
|  50|  50| def _Color(fg=None, bg=None, attr=None):
[INFO][02:00:54] Applied 'ShowPatchAction' on 'color.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/color.py
|    |++++| /app/color.py
|  48|  48| 
|  49|  49| 
|  50|  50| def _Color(fg=None, bg=None, attr=None):
|  51|    |-  fg = COLORS[fg]
|  52|    |-  bg = COLORS[bg]
|  53|    |-  attr = ATTRS[attr]
|  54|    |-
|  55|    |-  if attr >= 0 or fg >= 0 or bg >= 0:
|  56|    |-    need_sep = False
|  57|    |-    code = "\033["
|  58|    |-
|  59|    |-    if attr >= 0:
|  60|    |-      code += chr(ord('0') + attr)
|  61|    |-      need_sep = True
|  62|    |-
|  63|    |-    if fg >= 0:
|  64|    |-      if need_sep:
|  65|    |-        code += ';'
|  66|    |-      need_sep = True
|  67|    |-
|  68|    |-      if fg < 8:
|  69|    |-        code += '3%c' % (ord('0') + fg)
|  70|    |-      else:
|  71|    |-        code += '38;5;%d' % fg
|  72|    |-
|  73|    |-    if bg >= 0:
|  74|    |-      if need_sep:
|  75|    |-        code += ';'
|  76|    |-
|  77|    |-      if bg < 8:
|  78|    |-        code += '4%c' % (ord('0') + bg)
|  79|    |-      else:
|  80|    |-        code += '48;5;%d' % bg
|  81|    |-    code += 'm'
|  82|    |-  else:
|  83|    |-    code = ''
|  84|    |-  return code
|    |  51|+    fg = COLORS[fg]
|    |  52|+    bg = COLORS[bg]
|    |  53|+    attr = ATTRS[attr]
|    |  54|+
|    |  55|+    if attr >= 0 or fg >= 0 or bg >= 0:
|    |  56|+        need_sep = False
|    |  57|+        code = "\033["
|    |  58|+
|    |  59|+        if attr >= 0:
|    |  60|+            code += chr(ord('0') + attr)
|    |  61|+            need_sep = True
|    |  62|+
|    |  63|+        if fg >= 0:
|    |  64|+            if need_sep:
|    |  65|+                code += ';'
|    |  66|+            need_sep = True
|    |  67|+
|    |  68|+            if fg < 8:
|    |  69|+                code += '3%c' % (ord('0') + fg)
|    |  70|+            else:
|    |  71|+                code += '38;5;%d' % fg
|    |  72|+
|    |  73|+        if bg >= 0:
|    |  74|+            if need_sep:
|    |  75|+                code += ';'
|    |  76|+
|    |  77|+            if bg < 8:
|    |  78|+                code += '4%c' % (ord('0') + bg)
|    |  79|+            else:
|    |  80|+                code += '48;5;%d' % bg
|    |  81|+        code += 'm'
|    |  82|+    else:
|    |  83|+        code = ''
|    |  84|+    return code
|  85|  85| 
|  86|  86| DEFAULT = None
|  87|  87| 
[INFO][02:00:54] Applied 'ShowPatchAction' on 'color.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/color.py
|    |++++| /app/color.py
|  87|  87| 
|  88|  88| 
|  89|  89| def SetDefaultColoring(state):
|  90|    |-  """Set coloring behavior to |state|.
|  91|    |-
|  92|    |-  This is useful for overriding config options via the command line.
|  93|    |-  """
|  94|    |-  if state is None:
|  95|    |-    # Leave it alone -- return quick!
|  96|    |-    return
|  97|    |-
|  98|    |-  global DEFAULT
|  99|    |-  state = state.lower()
| 100|    |-  if state in ('auto',):
| 101|    |-    DEFAULT = state
| 102|    |-  elif state in ('always', 'yes', 'true', True):
| 103|    |-    DEFAULT = 'always'
| 104|    |-  elif state in ('never', 'no', 'false', False):
| 105|    |-    DEFAULT = 'never'
|    |  90|+    """Set coloring behavior to |state|.
|    |  91|+
|    |  92|+    This is useful for overriding config options via the command line.
|    |  93|+    """
|    |  94|+    if state is None:
|    |  95|+        # Leave it alone -- return quick!
|    |  96|+        return
|    |  97|+
|    |  98|+    global DEFAULT
|    |  99|+    state = state.lower()
|    | 100|+    if state in ('auto',):
|    | 101|+        DEFAULT = state
|    | 102|+    elif state in ('always', 'yes', 'true', True):
|    | 103|+        DEFAULT = 'always'
|    | 104|+    elif state in ('never', 'no', 'false', False):
|    | 105|+        DEFAULT = 'never'
| 106| 106| 
| 107| 107| 
| 108| 108| class Coloring(object):

[INFO][02:00:54] Applied 'ShowPatchAction' on 'color.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/color.py
|    |++++| /app/color.py
| 106| 106| 
| 107| 107| 
| 108| 108| class Coloring(object):
| 109|    |-  def __init__(self, config, section_type):
| 110|    |-    self._section = 'color.%s' % section_type
| 111|    |-    self._config = config
| 112|    |-    self._out = sys.stdout
| 113|    |-
| 114|    |-    on = DEFAULT
| 115|    |-    if on is None:
| 116|    |-      on = self._config.GetString(self._section)
| 117|    |-      if on is None:
| 118|    |-        on = self._config.GetString('color.ui')
| 119|    |-
| 120|    |-    if on == 'auto':
| 121|    |-      if pager.active or os.isatty(1):
| 122|    |-        self._on = True
| 123|    |-      else:
| 124|    |-        self._on = False
| 125|    |-    elif on in ('true', 'always'):
| 126|    |-      self._on = True
| 127|    |-    else:
| 128|    |-      self._on = False
| 129|    |-
| 130|    |-  def redirect(self, out):
| 131|    |-    self._out = out
| 132|    |-
| 133|    |-  @property
| 134|    |-  def is_on(self):
| 135|    |-    return self._on
| 136|    |-
| 137|    |-  def write(self, fmt, *args):
| 138|    |-    self._out.write(fmt % args)
| 139|    |-
| 140|    |-  def flush(self):
| 141|    |-    self._out.flush()
| 142|    |-
| 143|    |-  def nl(self):
| 144|    |-    self._out.write('\n')
| 145|    |-
| 146|    |-  def printer(self, opt=None, fg=None, bg=None, attr=None):
| 147|    |-    s = self
| 148|    |-    c = self.colorer(opt, fg, bg, attr)
| 149|    |-
| 150|    |-    def f(fmt, *args):
| 151|    |-      s._out.write(c(fmt, *args))
| 152|    |-    return f
| 153|    |-
| 154|    |-  def nofmt_printer(self, opt=None, fg=None, bg=None, attr=None):
| 155|    |-    s = self
| 156|    |-    c = self.nofmt_colorer(opt, fg, bg, attr)
| 157|    |-
| 158|    |-    def f(fmt):
| 159|    |-      s._out.write(c(fmt))
| 160|    |-    return f
| 161|    |-
| 162|    |-  def colorer(self, opt=None, fg=None, bg=None, attr=None):
| 163|    |-    if self._on:
| 164|    |-      c = self._parse(opt, fg, bg, attr)
| 165|    |-
| 166|    |-      def f(fmt, *args):
| 167|    |-        output = fmt % args
| 168|    |-        return ''.join([c, output, RESET])
| 169|    |-      return f
| 170|    |-    else:
| 171|    |-
| 172|    |-      def f(fmt, *args):
| 173|    |-        return fmt % args
| 174|    |-      return f
| 175|    |-
| 176|    |-  def nofmt_colorer(self, opt=None, fg=None, bg=None, attr=None):
| 177|    |-    if self._on:
| 178|    |-      c = self._parse(opt, fg, bg, attr)
| 179|    |-
| 180|    |-      def f(fmt):
| 181|    |-        return ''.join([c, fmt, RESET])
| 182|    |-      return f
| 183|    |-    else:
| 184|    |-      def f(fmt):
| 185|    |-        return fmt
| 186|    |-      return f
| 187|    |-
| 188|    |-  def _parse(self, opt, fg, bg, attr):
| 189|    |-    if not opt:
| 190|    |-      return _Color(fg, bg, attr)
| 191|    |-
| 192|    |-    v = self._config.GetString('%s.%s' % (self._section, opt))
| 193|    |-    if v is None:
| 194|    |-      return _Color(fg, bg, attr)
| 195|    |-
| 196|    |-    v = v.strip().lower()
| 197|    |-    if v == "reset":
| 198|    |-      return RESET
| 199|    |-    elif v == '':
| 200|    |-      return _Color(fg, bg, attr)
| 201|    |-
| 202|    |-    have_fg = False
| 203|    |-    for a in v.split(' '):
| 204|    |-      if is_color(a):
| 205|    |-        if have_fg:
| 206|    |-          bg = a
|    | 109|+
|    | 110|+    def __init__(self, config, section_type):
|    | 111|+        self._section = 'color.%s' % section_type
|    | 112|+        self._config = config
|    | 113|+        self._out = sys.stdout
|    | 114|+
|    | 115|+        on = DEFAULT
|    | 116|+        if on is None:
|    | 117|+            on = self._config.GetString(self._section)
|    | 118|+            if on is None:
|    | 119|+                on = self._config.GetString('color.ui')
|    | 120|+
|    | 121|+        if on == 'auto':
|    | 122|+            if pager.active or os.isatty(1):
|    | 123|+                self._on = True
|    | 124|+            else:
|    | 125|+                self._on = False
|    | 126|+        elif on in ('true', 'always'):
|    | 127|+            self._on = True
| 207| 128|         else:
| 208|    |-          fg = a
| 209|    |-      elif is_attr(a):
| 210|    |-        attr = a
| 211|    |-
| 212|    |-    return _Color(fg, bg, attr)
|    | 129|+            self._on = False
|    | 130|+
|    | 131|+    def redirect(self, out):
|    | 132|+        self._out = out
|    | 133|+
|    | 134|+    @property
|    | 135|+    def is_on(self):
|    | 136|+        return self._on
|    | 137|+
|    | 138|+    def write(self, fmt, *args):
|    | 139|+        self._out.write(fmt % args)
|    | 140|+
|    | 141|+    def flush(self):
|    | 142|+        self._out.flush()
|    | 143|+
|    | 144|+    def nl(self):
|    | 145|+        self._out.write('\n')
|    | 146|+
|    | 147|+    def printer(self, opt=None, fg=None, bg=None, attr=None):
|    | 148|+        s = self
|    | 149|+        c = self.colorer(opt, fg, bg, attr)
|    | 150|+
|    | 151|+        def f(fmt, *args):
|    | 152|+            s._out.write(c(fmt, *args))
|    | 153|+        return f
|    | 154|+
|    | 155|+    def nofmt_printer(self, opt=None, fg=None, bg=None, attr=None):
|    | 156|+        s = self
|    | 157|+        c = self.nofmt_colorer(opt, fg, bg, attr)
|    | 158|+
|    | 159|+        def f(fmt):
|    | 160|+            s._out.write(c(fmt))
|    | 161|+        return f
|    | 162|+
|    | 163|+    def colorer(self, opt=None, fg=None, bg=None, attr=None):
|    | 164|+        if self._on:
|    | 165|+            c = self._parse(opt, fg, bg, attr)
|    | 166|+
|    | 167|+            def f(fmt, *args):
|    | 168|+                output = fmt % args
|    | 169|+                return ''.join([c, output, RESET])
|    | 170|+            return f
|    | 171|+        else:
|    | 172|+
|    | 173|+            def f(fmt, *args):
|    | 174|+                return fmt % args
|    | 175|+            return f
|    | 176|+
|    | 177|+    def nofmt_colorer(self, opt=None, fg=None, bg=None, attr=None):
|    | 178|+        if self._on:
|    | 179|+            c = self._parse(opt, fg, bg, attr)
|    | 180|+
|    | 181|+            def f(fmt):
|    | 182|+                return ''.join([c, fmt, RESET])
|    | 183|+            return f
|    | 184|+        else:
|    | 185|+            def f(fmt):
|    | 186|+                return fmt
|    | 187|+            return f
|    | 188|+
|    | 189|+    def _parse(self, opt, fg, bg, attr):
|    | 190|+        if not opt:
|    | 191|+            return _Color(fg, bg, attr)
|    | 192|+
|    | 193|+        v = self._config.GetString('%s.%s' % (self._section, opt))
|    | 194|+        if v is None:
|    | 195|+            return _Color(fg, bg, attr)
|    | 196|+
|    | 197|+        v = v.strip().lower()
|    | 198|+        if v == "reset":
|    | 199|+            return RESET
|    | 200|+        elif v == '':
|    | 201|+            return _Color(fg, bg, attr)
|    | 202|+
|    | 203|+        have_fg = False
|    | 204|+        for a in v.split(' '):
|    | 205|+            if is_color(a):
|    | 206|+                if have_fg:
|    | 207|+                    bg = a
|    | 208|+                else:
|    | 209|+                    fg = a
|    | 210|+            elif is_attr(a):
|    | 211|+                attr = a
|    | 212|+
|    | 213|+        return _Color(fg, bg, attr)
[INFO][02:00:54] Applied 'ShowPatchAction' on 'color.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/project.py
|    |++++| /app/project.py
|  41|  41| 
|  42|  42| from pyversion import is_python3
|  43|  43| if is_python3():
|  44|    |-  import urllib.parse
|    |  44|+    import urllib.parse
|  45|  45| else:
|  46|    |-  import imp
|  47|    |-  import urlparse
|  48|    |-  urllib = imp.new_module('urllib')
|  49|    |-  urllib.parse = urlparse
|  50|    |-  # pylint:disable=W0622
|  51|    |-  input = raw_input
|  52|    |-  # pylint:enable=W0622
|    |  46|+    import imp
|    |  47|+    import urlparse
|    |  48|+    urllib = imp.new_module('urllib')
|    |  49|+    urllib.parse = urlparse
|    |  50|+    # pylint:disable=W0622
|    |  51|+    input = raw_input
|    |  52|+    # pylint:enable=W0622
|  53|  53| 
|  54|  54| 
|  55|  55| def _lwrite(path, content):
[INFO][02:00:55] Applied 'ShowPatchAction' on 'project.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/project.py
|    |++++| /app/project.py
|  53|  53| 
|  54|  54| 
|  55|  55| def _lwrite(path, content):
|  56|    |-  lock = '%s.lock' % path
|  57|    |-
|  58|    |-  fd = open(lock, 'w')
|  59|    |-  try:
|  60|    |-    fd.write(content)
|  61|    |-  finally:
|  62|    |-    fd.close()
|  63|    |-
|  64|    |-  try:
|  65|    |-    os.rename(lock, path)
|  66|    |-  except OSError:
|  67|    |-    os.remove(lock)
|  68|    |-    raise
|    |  56|+    lock = '%s.lock' % path
|    |  57|+
|    |  58|+    fd = open(lock, 'w')
|    |  59|+    try:
|    |  60|+        fd.write(content)
|    |  61|+    finally:
|    |  62|+        fd.close()
|    |  63|+
|    |  64|+    try:
|    |  65|+        os.rename(lock, path)
|    |  66|+    except OSError:
|    |  67|+        os.remove(lock)
|    |  68|+        raise
|  69|  69| 
|  70|  70| 
|  71|  71| def _error(fmt, *args):
[INFO][02:00:55] Applied 'ShowPatchAction' on 'project.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.

|----|    | /app/project.py
|    |++++| /app/project.py
|  69|  69| 
|  70|  70| 
|  71|  71| def _error(fmt, *args):
|  72|    |-  msg = fmt % args
|  73|    |-  print('error: %s' % msg, file=sys.stderr)
|    |  72|+    msg = fmt % args
|    |  73|+    print('error: %s' % msg, file=sys.stderr)
|  74|  74| 
|  75|  75| 
|  76|  76| def _warn(fmt, *args):
[INFO][02:00:55] Applied 'ShowPatchAction' on 'project.py' from 'PEP8Bear'.|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.

|----|    | /app/project.py
|    |++++| /app/project.py
|  74|  74| 
|  75|  75| 
|  76|  76| def _warn(fmt, *args):
|  77|    |-  msg = fmt % args
|  78|    |-  print('warn: %s' % msg, file=sys.stderr)
|    |  77|+    msg = fmt % args
|    |  78|+    print('warn: %s' % msg, file=sys.stderr)
|  79|  79| 
|  80|  80| 
|  81|  81| def not_rev(r):
[INFO][02:00:55] Applied 'ShowPatchAction' on 'project.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/project.py
|    |++++| /app/project.py
|  79|  79| 
|  80|  80| 
|  81|  81| def not_rev(r):
|  82|    |-  return '^' + r
|    |  82|+    return '^' + r
|  83|  83| 
|  84|  84| 
|  85|  85| def sq(r):
[INFO][02:00:55] Applied 'ShowPatchAction' on 'project.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/project.py
|    |++++| /app/project.py
|  83|  83| 
|  84|  84| 
|  85|  85| def sq(r):
|  86|    |-  return "'" + r.replace("'", "'\''") + "'"
|    |  86|+    return "'" + r.replace("'", "'\''") + "'"
|  87|  87| 
|  88|  88| _project_hook_list = None
|  89|  89| 
[INFO][02:00:55] Applied 'ShowPatchAction' on 'project.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/project.py
|    |++++| /app/project.py
|  89|  89| 
|  90|  90| 
|  91|  91| def _ProjectHooks():
|  92|    |-  """List the hooks present in the 'hooks' directory.
|  93|    |-
|  94|    |-  These hooks are project hooks and are copied to the '.git/hooks' directory
|  95|    |-  of all subprojects.
|  96|    |-
|  97|    |-  This function caches the list of hooks (based on the contents of the
|  98|    |-  'repo/hooks' directory) on the first call.
|  99|    |-
| 100|    |-  Returns:
| 101|    |-    A list of absolute paths to all of the files in the hooks directory.
| 102|    |-  """
| 103|    |-  global _project_hook_list
| 104|    |-  if _project_hook_list is None:
| 105|    |-    d = os.path.realpath(os.path.abspath(os.path.dirname(__file__)))
| 106|    |-    d = os.path.join(d, 'hooks')
| 107|    |-    _project_hook_list = [os.path.join(d, x) for x in os.listdir(d)]
| 108|    |-  return _project_hook_list
|    |  92|+    """List the hooks present in the 'hooks' directory.
|    |  93|+
|    |  94|+    These hooks are project hooks and are copied to the '.git/hooks' directory
|    |  95|+    of all subprojects.
|    |  96|+
|    |  97|+    This function caches the list of hooks (based on the contents of the
|    |  98|+    'repo/hooks' directory) on the first call.
|    |  99|+
|    | 100|+    Returns:
|    | 101|+      A list of absolute paths to all of the files in the hooks directory.
|    | 102|+    """
|    | 103|+    global _project_hook_list
|    | 104|+    if _project_hook_list is None:
|    | 105|+        d = os.path.realpath(os.path.abspath(os.path.dirname(__file__)))
|    | 106|+        d = os.path.join(d, 'hooks')
|    | 107|+        _project_hook_list = [os.path.join(d, x) for x in os.listdir(d)]
|    | 108|+    return _project_hook_list
| 109| 109| 
| 110| 110| 
| 111| 111| class DownloadedChange(object):
[INFO][02:00:55] Applied 'ShowPatchAction' on 'project.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/project.py
|    |++++| /app/project.py
| 109| 109| 
| 110| 110| 
| 111| 111| class DownloadedChange(object):
| 112|    |-  _commit_cache = None
| 113|    |-
| 114|    |-  def __init__(self, project, base, change_id, ps_id, commit):
| 115|    |-    self.project = project
| 116|    |-    self.base = base
| 117|    |-    self.change_id = change_id
| 118|    |-    self.ps_id = ps_id
| 119|    |-    self.commit = commit
| 120|    |-
| 121|    |-  @property
| 122|    |-  def commits(self):
| 123|    |-    if self._commit_cache is None:
| 124|    |-      self._commit_cache = self.project.bare_git.rev_list('--abbrev=8',
| 125|    |-                                                          '--abbrev-commit',
| 126|    |-                                                          '--pretty=oneline',
| 127|    |-                                                          '--reverse',
| 128|    |-                                                          '--date-order',
| 129|    |-                                                          not_rev(self.base),
| 130|    |-                                                          self.commit,
| 131|    |-                                                          '--')
| 132|    |-    return self._commit_cache
|    | 112|+    _commit_cache = None
|    | 113|+
|    | 114|+    def __init__(self, project, base, change_id, ps_id, commit):
|    | 115|+        self.project = project
|    | 116|+        self.base = base
|    | 117|+        self.change_id = change_id
|    | 118|+        self.ps_id = ps_id
|    | 119|+        self.commit = commit
|    | 120|+
|    | 121|+    @property
|    | 122|+    def commits(self):
|    | 123|+        if self._commit_cache is None:
|    | 124|+            self._commit_cache = self.project.bare_git.rev_list('--abbrev=8',
|    | 125|+                                                                '--abbrev-commit',
|    | 126|+                                                                '--pretty=oneline',
|    | 127|+                                                                '--reverse',
|    | 128|+                                                                '--date-order',
|    | 129|+                                                                not_rev(
|    | 130|+                                                                    self.base),
|    | 131|+                                                                self.commit,
|    | 132|+                                                                '--')
|    | 133|+        return self._commit_cache
| 133| 134| 
| 134| 135| 
| 135| 136| class ReviewableBranch(object):
[INFO][02:00:55] Applied 'ShowPatchAction' on 'project.py' from 'PEP8Bear'.
|    | [NORMAL] PEP8Bear:
|    | The code does not comply to PEP8.
|----|    | /app/project.py
|    |++++| /app/project.py
| 133| 133| 
| 134| 134| 
| 135| 135| class ReviewableBranch(object):
| 136|    |-  _commit_cache = None
| 137|    |-
| 138|    |-  def __init__(self, project, branch, base):
| 139|    |-    self.project = project
| 140|    |-    self.branch = branch
| 141|    |-    self.base = base
| 142|    |-
| 143|    |-  @property
| 144|    |-  def name(self):
| 145|    |-    return self.branch.name
| 146|    |-
| 147|    |-  @property
| 148|    |-  def commits(self):
| 149|    |-    if self._commit_cache is None:
| 150|    |-      self._commit_cache = self.project.bare_git.rev_list('--abbrev=8',
| 151|    |-                                                          '--abbrev-commit',
| 152|    |-                                                          '--pretty=oneline',
| 153|    |-                                                          '--reverse',
| 154|    |-                                                          '--date-order',
| 155|    |-                                                          not_rev(self.base),
| 156|    |-                                                          R_HEADS + self.name,
| 157|    |-                                                          '--')
| 158|    |-    return self._commit_cache
| 159|    |-
| 160|    |-  @property
| 161|    |-  def unabbrev_commits(self):
| 162|    |-    r = dict()
| 163|    |-    for commit in self.project.bare_git.rev_list(not_rev(self.base),
| 164|    |-                                                 R_HEADS + self.name,
| 165|    |-                                                 '--'):
| 166|    |-      r[commit[0:8]] = commit
| 167|    |-    return r
| 168|    |-
| 169|    |-  @property
| 170|    |-  def date(self):
| 171|    |-    return self.project.bare_git.log('--pretty=format:%cd',
| 172|    |-                                     '-n', '1',
| 173|    |-                                     R_HEADS + self.name,
| 174|    |-                                     '--')
| 175|    |-
| 176|    |-  def UploadForReview(self, people,
| 177|    |-                      auto_topic=False,
| 178|    |-                      draft=False,
| 179|    |-                      dest_branch=None):
