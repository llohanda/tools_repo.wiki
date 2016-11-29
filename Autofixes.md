- [Autofixes](https://github.com/chocochino/tools_repo/wiki/Autofixes#autofixes)
  - [apply-patches-sans-whitespace-changes.diff](https://github.com/chocochino/tools_repo/wiki/Autofixes#apply-patches-sans-whitespace-changesdiff)
  - [apply-patches-with-whitespace-changes.diff](https://github.com/chocochino/tools_repo/wiki/Autofixes#apply-patches-with-whitespace-changesdiff)
  - [Automatically fixed problems](https://github.com/chocochino/tools_repo/wiki/Autofixes#automatically-fixed-problems)

# Autofixes

## Automatically fixed problems

- Markdown
  - Lack of back ticks for code snippets
  - Lack of `<>` for links
- Python
  - Line length exceeded maximum
  - Indentation less than 4 spaces

## Remaining problems

- YAML
  - Missing document start "---"
  - Missing new line at end of file
  - Broken link
  - Line length > 80
- Markdown
  - Broken link

## apply-patches-sans-whitespace-changes.diff

Output of `git --no-pager diff --ignore-all-space --ignore-blank-lines`:

```
diff --git a/README.md b/README.md
index e35f8e9..b4ff8f9 100644
--- a/README.md
+++ b/README.md
@@ -6,9 +6,9 @@ development workflow.  Repo is not meant to replace Git, only to make it
 easier to work with Git.  The repo command is an executable Python script
 that you can put anywhere in your path.
 
-* Homepage: https://code.google.com/p/git-repo/
-* Bug reports: https://code.google.com/p/git-repo/issues/
-* Source: https://code.google.com/p/git-repo/
-* Overview: https://source.android.com/source/developing.html
-* Docs: https://source.android.com/source/using-repo.html
-* [Submitting patches](./SUBMITTING_PATCHES.md)
+- Homepage: <https://code.google.com/p/git-repo/>
+- Bug reports: <https://code.google.com/p/git-repo/issues/>
+- Source: <https://code.google.com/p/git-repo/>
+- Overview: <https://source.android.com/source/developing.html>
+- Docs: <https://source.android.com/source/using-repo.html>
+- [Submitting patches](./SUBMITTING_PATCHES.md)
diff --git a/SUBMITTING_PATCHES.md b/SUBMITTING_PATCHES.md
index 07f7661..beeb73d 100644
--- a/SUBMITTING_PATCHES.md
+++ b/SUBMITTING_PATCHES.md
@@ -42,7 +39,9 @@ probably need to split up your commit to finer grained pieces.
 
 Run `pyflakes` on changed modules:
 
+```
 pyflakes file.py
+```
 
 Ideally there should be no new errors or warnings introduced.
 
@@ -50,11 +49,11 @@ Ideally there should be no new errors or warnings introduced.
 
 Run `flake8` on changes modules:
 
+```
 flake8 file.py
+```
 
-Note that repo generally follows [Google's python style guide]
-(https://google.github.io/styleguide/pyguide.html) rather than [PEP 8]
-(https://www.python.org/dev/peps/pep-0008/), so it's possible that
+Note that repo generally follows [Google's python style guide](https://google.github.io/styleguide/pyguide.html) rather than [PEP 8](https://www.python.org/dev/peps/pep-0008/), so it's possible that
 the output of `flake8` will be quite noisy. It's not mandatory to
 avoid all warnings, but at least the maximum line length should be
 followed.
@@ -85,36 +83,42 @@ Do not email your patches to anyone.
 
 Instead, login to the Gerrit Code Review tool at:
 
-  https://gerrit-review.googlesource.com/
+  <https://gerrit-review.googlesource.com/>
 
 Ensure you have completed one of the necessary contributor
 agreements, providing documentation to the project maintainers that
 they have right to redistribute your work under the Apache License:
 
-  https://gerrit-review.googlesource.com/#/settings/agreements
+  <https://gerrit-review.googlesource.com/#/settings/agreements>
 
 Ensure you have obtained an HTTP password to authenticate:
 
-  https://gerrit-review.googlesource.com/new-password
+  <https://gerrit-review.googlesource.com/new-password>
 
 Ensure that you have the local commit hook installed to automatically
 add a ChangeId to your commits:
 
+```
 curl -Lo `git rev-parse --git-dir`/hooks/commit-msg https://gerrit-review.googlesource.com/tools/hooks/commit-msg
 chmod +x `git rev-parse --git-dir`/hooks/commit-msg
+```
 
 If you have already committed your changes you will need to amend the commit
 to get the ChangeId added.
 
+```
 git commit --amend
+```
 
 Push your patches over HTTPS to the review server, possibly through
 a remembered remote to make this easier in the future:
 
+```
 git config remote.review.url https://gerrit-review.googlesource.com/git-repo
 git config remote.review.push HEAD:refs/for/master
 
 git push review
+```
 
 You will be automatically emailed a copy of your commits, and any
 comments made by the project maintainers.
diff --git a/command.py b/command.py
index 2ff0a34..4977cce 100644
--- a/command.py
+++ b/command.py
@@ -169,7 +169,8 @@ class Command(object):
                     project = self._GetProjectByPath(manifest, path)
 
                     # If it's not a derived project, update path->project mapping and
-          # search again, as arg might actually point to a derived subproject.
+                    # search again, as arg might actually point to a derived
+                    # subproject.
                     if (project and not project.Derived and (submodules_ok or
                                                              project.sync_s)):
                         search_again = False
@@ -177,7 +178,8 @@ class Command(object):
                             self._UpdatePathToProjectMap(subproject)
                             search_again = True
                         if search_again:
-              project = self._GetProjectByPath(manifest, path) or project
+                            project = self._GetProjectByPath(
+                                manifest, path) or project
 
                     if project:
                         projects = [project]
@@ -203,7 +205,8 @@ class Command(object):
         patterns = [re.compile(r'%s' % a, re.IGNORECASE) for a in args]
         for project in self.GetProjects(''):
             for pattern in patterns:
-        match = pattern.search(project.name) or pattern.search(project.relpath)
+                match = pattern.search(
+                    project.name) or pattern.search(project.relpath)
                 if not inverse and match:
                     result.append(project)
                     break
diff --git a/git_command.py b/git_command.py
index 9f7d293..e2d2d37 100644
--- a/git_command.py
+++ b/git_command.py
@@ -185,7 +200,8 @@ class GitCommand(object):
             cwd = None
         command.append(cmdv[0])
         # Need to use the --progress flag for fetch/clone so output will be
-    # displayed as by default git only does progress output if stderr is a TTY.
+        # displayed as by default git only does progress output if stderr is a
+        # TTY.
         if sys.stderr.isatty() and cmdv[0] in ('fetch', 'clone'):
             if '--progress' not in cmdv and '--quiet' not in cmdv:
                 command.append('--progress')
diff --git a/git_config.py b/git_config.py
index e223678..9316f4f 100644
--- a/git_config.py
+++ b/git_config.py
@@ -432,7 +437,8 @@ def _open_ssh(host, port=None):
         # Since the key wasn't in _master_keys, we think that master isn't running.
         # ...but before actually starting a master, we'll double-check.  This can
         # be important because we can't tell that that 'git@myhost.com' is the same
-    # as 'myhost.com' where "User git" is setup in the user's ~/.ssh/config file.
+        # as 'myhost.com' where "User git" is setup in the user's ~/.ssh/config
+        # file.
         check_command = command_base + ['-O', 'check']
         try:
             Trace(': %s', ' '.join(check_command))
@@ -639,17 +651,20 @@ class Remote(object):
                         # If `info` contains '<', we assume the server gave us some sort
                         # of HTML response back, like maybe a login page.
                         #
-            # Assume HTTP if SSH is not enabled or ssh_info doesn't look right.
+                        # Assume HTTP if SSH is not enabled or ssh_info doesn't
+                        # look right.
                         self._review_url = http_url
                     else:
                         host, port = info.split()
-            self._review_url = self._SshReviewUrl(userEmail, host, port)
+                        self._review_url = self._SshReviewUrl(
+                            userEmail, host, port)
                 except urllib.error.HTTPError as e:
                     raise UploadError('%s: %s' % (self.review, str(e)))
                 except urllib.error.URLError as e:
                     raise UploadError('%s: %s' % (self.review, str(e)))
                 except HTTPException as e:
-          raise UploadError('%s: %s' % (self.review, e.__class__.__name__))
+                    raise UploadError('%s: %s' %
+                                      (self.review, e.__class__.__name__))
 
                 REVIEW_CACHE[u] = self._review_url
         return self._review_url + self.projectname
diff --git a/main.py b/main.py
index c5f1e9c..e59bee4 100755
--- a/main.py
+++ b/main.py
@@ -194,9 +196,11 @@ class _Repo(object):
             result = 1
         except InvalidProjectGroupsError as e:
             if e.name:
-        print('error: project group must be enabled for project %s' % e.name, file=sys.stderr)
+                print('error: project group must be enabled for project %s' %
+                      e.name, file=sys.stderr)
             else:
-        print('error: project group must be enabled for the project in the current directory', file=sys.stderr)
+                print(
+                    'error: project group must be enabled for the project in the current directory', file=sys.stderr)
             result = 1
         finally:
             elapsed = time.time() - start
@@ -204,7 +208,8 @@ class _Repo(object):
             minutes, seconds = divmod(remainder, 60)
             if gopts.time:
                 if hours == 0:
-          print('real\t%dm%.3fs' % (minutes, seconds), file=sys.stderr)
+                    print('real\t%dm%.3fs' %
+                          (minutes, seconds), file=sys.stderr)
                 else:
                     print('real\t%dh%dm%.3fs' % (hours, minutes, seconds),
                           file=sys.stderr)
@@ -314,8 +324,10 @@ class _UserAgentHandler(urllib.request.BaseHandler):
         req.add_header('User-Agent', _UserAgent())
         return req
 
+
 def _AddPasswordFromUserInput(handler, msg, req):
-  # If repo could not find auth info from netrc, try to get it from user input
+    # If repo could not find auth info from netrc, try to get it from user
+    # input
     url = req.get_full_url()
     user, password = handler.passwd.find_user_password(None, url)
     if user is None:
@@ -381,7 +401,8 @@ class _KerberosAuthHandler(urllib.request.BaseHandler):
 
     def http_error_401(self, req, fp, code, msg, headers):  # pylint:disable=unused-argument
         host = req.get_host()
-    retry = self.http_error_auth_reqed('www-authenticate', host, req, headers)
+        retry = self.http_error_auth_reqed(
+            'www-authenticate', host, req, headers)
         return retry
 
     def http_error_auth_reqed(self, auth_header, host, req, headers):
@@ -402,7 +423,8 @@ class _KerberosAuthHandler(urllib.request.BaseHandler):
             req.add_unredirected_header('Authorization', neghdr)
             response = self.parent.open(req)
 
-      srvauth = self._negotiate_get_authdata(auth_header, response.info())
+            srvauth = self._negotiate_get_authdata(
+                auth_header, response.info())
             if self._validate_response(srvauth):
                 return response
         except kerberos.GSSError:
@@ -474,7 +497,8 @@ def init_http():
 
     if 'http_proxy' in os.environ:
         url = os.environ['http_proxy']
-    handlers.append(urllib.request.ProxyHandler({'http': url, 'https': url}))
+        handlers.append(urllib.request.ProxyHandler(
+            {'http': url, 'https': url}))
     if 'REPO_CURL_VERBOSE' in os.environ:
         handlers.append(urllib.request.HTTPHandler(debuglevel=1))
         handlers.append(urllib.request.HTTPSHandler(debuglevel=1))
diff --git a/manifest_xml.py b/manifest_xml.py
index 0859e1f..0efa153 100644
--- a/manifest_xml.py
+++ b/manifest_xml.py
@@ -132,11 +136,13 @@ class XmlManifest(object):
         self.isGitcClient = False
 
         self.repoProject = MetaProject(self, 'repo',
-      gitdir   = os.path.join(repodir, 'repo/.git'),
+                                       gitdir=os.path.join(
+                                           repodir, 'repo/.git'),
                                        worktree=os.path.join(repodir, 'repo'))
 
         self.manifestProject = MetaProject(self, 'manifests',
-      gitdir   = os.path.join(repodir, 'manifests.git'),
+                                           gitdir=os.path.join(
+                                               repodir, 'manifests.git'),
                                            worktree=os.path.join(repodir, 'manifests'))
 
         self._Unload()
@@ -166,7 +172,8 @@ class XmlManifest(object):
                 os.remove(self.manifestFile)
             os.symlink('manifests/%s' % name, self.manifestFile)
         except OSError as e:
-      raise ManifestParseError('cannot link manifest %s: %s' % (name, str(e)))
+            raise ManifestParseError(
+                'cannot link manifest %s: %s' % (name, str(e)))
 
     def _RemoteToXml(self, r, doc, root):
         e = doc.createElement('remote')
@@ -205,7 +212,8 @@ class XmlManifest(object):
         if self.notice:
             notice_element = root.appendChild(doc.createElement('notice'))
             notice_lines = self.notice.splitlines()
-      indented_notice = ('\n'.join(" "*4 + line for line in notice_lines))[4:]
+            indented_notice = (
+                '\n'.join(" "*4 + line for line in notice_lines))[4:]
             notice_element.appendChild(doc.createTextNode(indented_notice))
 
         d = self.default
@@ -285,7 +293,8 @@ class XmlManifest(object):
                         # isn't our value
                         e.setAttribute('upstream', p.revisionExpr)
             else:
-        revision = self.remotes[p.remote.orig_name].revision or d.revisionExpr
+                revision = self.remotes[
+                    p.remote.orig_name].revision or d.revisionExpr
                 if not revision or revision != p.revisionExpr:
                     e.setAttribute('revision', p.revisionExpr)
                 if p.upstream and p.upstream != p.revisionExpr:
@@ -425,12 +434,14 @@ class XmlManifest(object):
                           file=sys.stderr)
                 nodes.append(self._ParseManifestXml(local, self.repodir))
 
-      local_dir = os.path.abspath(os.path.join(self.repodir, LOCAL_MANIFESTS_DIR_NAME))
+            local_dir = os.path.abspath(os.path.join(
+                self.repodir, LOCAL_MANIFESTS_DIR_NAME))
             try:
                 for local_file in sorted(os.listdir(local_dir)):
                     if local_file.endswith('.xml'):
                         local = os.path.join(local_dir, local_file)
-            nodes.append(self._ParseManifestXml(local, self.repodir))
+                        nodes.append(self._ParseManifestXml(
+                            local, self.repodir))
             except OSError:
                 pass
 
@@ -438,7 +449,8 @@ class XmlManifest(object):
                 self._ParseManifest(nodes)
             except ManifestParseError as e:
                 # There was a problem parsing, unload ourselves in case they catch
-        # this error and try again later, we will show the correct error
+                # this error and try again later, we will show the correct
+                # error
                 self._Unload()
                 raise e
 
@@ -452,7 +464,8 @@ class XmlManifest(object):
         try:
             root = xml.dom.minidom.parse(path)
         except (OSError, xml.parsers.expat.ExpatError) as e:
-      raise ManifestParseError("error parsing manifest %s: %s" % (path, e))
+            raise ManifestParseError(
+                "error parsing manifest %s: %s" % (path, e))
 
         if not root or not root.childNodes:
             raise ManifestParseError("no root node in %s" % (path,))
@@ -465,7 +478,8 @@ class XmlManifest(object):
 
         nodes = []
         for node in manifest.childNodes:  # pylint:disable=W0631
-                                      # We only get here if manifest is initialised
+                                          # We only get here if manifest is
+                                          # initialised
             if node.nodeName == 'include':
                 name = self._reqatt(node, 'name')
                 fp = os.path.join(include_root, name)
@@ -564,7 +578,8 @@ class XmlManifest(object):
                     if groups:
                         p.groups.extend(groups)
             if node.nodeName == 'repo-hooks':
-        # Get the name of the project and the (space-separated) list of enabled.
+                # Get the name of the project and the (space-separated) list of
+                # enabled.
                 repo_hooks_project = self._reqatt(node, 'in-project')
                 enabled_repo_hooks = self._reqatt(node, 'enabled-list').split()
 
@@ -623,8 +637,10 @@ class XmlManifest(object):
 
         if name is None:
             s = m_url.rindex('/') + 1
-      manifestUrl = self.manifestProject.config.GetString('remote.origin.url')
-      remote = _XmlRemote('origin', fetch=m_url[:s], manifestUrl=manifestUrl)
+            manifestUrl = self.manifestProject.config.GetString(
+                'remote.origin.url')
+            remote = _XmlRemote('origin', fetch=m_url[
+                                :s], manifestUrl=manifestUrl)
             name = m_url[s:]
 
         if name.endswith('.git'):
@@ -663,7 +679,8 @@ class XmlManifest(object):
         revision = node.getAttribute('revision')
         if revision == '':
             revision = None
-    manifestUrl = self.manifestProject.config.GetString('remote.origin.url')
+        manifestUrl = self.manifestProject.config.GetString(
+            'remote.origin.url')
         return _XmlRemote(name, alias, fetch, pushUrl, manifestUrl, review, revision)
 
     def _ParseDefault(self, node):
@@ -799,7 +816,8 @@ class XmlManifest(object):
                 raise ManifestParseError('invalid clone-depth %s in %s' %
                                          (clone_depth, self.manifestFile))
 
-    dest_branch = node.getAttribute('dest-branch') or self._default.destBranchExpr
+        dest_branch = node.getAttribute(
+            'dest-branch') or self._default.destBranchExpr
 
         upstream = node.getAttribute('upstream')
 
@@ -809,7 +827,8 @@ class XmlManifest(object):
         groups = self._ParseGroups(groups)
 
         if parent is None:
-      relpath, worktree, gitdir, objdir = self.GetProjectPaths(name, path)
+            relpath, worktree, gitdir, objdir = self.GetProjectPaths(
+                name, path)
         else:
             relpath, worktree, gitdir, objdir = \
                 self.GetSubprojectPaths(parent, name, path)
@@ -848,7 +867,8 @@ class XmlManifest(object):
             if n.nodeName == 'annotation':
                 self._ParseAnnotation(project, n)
             if n.nodeName == 'project':
-        project.subprojects.append(self._ParseProject(n, parent = project))
+                project.subprojects.append(
+                    self._ParseProject(n, parent=project))
 
         return project
 
@@ -861,7 +881,8 @@ class XmlManifest(object):
         else:
             worktree = os.path.join(self.topdir, path).replace('\\', '/')
             gitdir = os.path.join(self.repodir, 'projects', '%s.git' % path)
-      objdir = os.path.join(self.repodir, 'project-objects', '%s.git' % name)
+            objdir = os.path.join(
+                self.repodir, 'project-objects', '%s.git' % name)
         return relpath, worktree, gitdir, objdir
 
     def GetProjectsWithName(self, name):
@@ -879,7 +900,8 @@ class XmlManifest(object):
     def GetSubprojectPaths(self, parent, name, path):
         relpath = self._JoinRelpath(parent.relpath, path)
         gitdir = os.path.join(parent.gitdir, 'subprojects', '%s.git' % path)
-    objdir = os.path.join(parent.gitdir, 'subproject-objects', '%s.git' % name)
+        objdir = os.path.join(
+            parent.gitdir, 'subproject-objects', '%s.git' % name)
         if self.IsMirror:
             worktree = None
         else:
diff --git a/project.py b/project.py
index 633ae07..c2d1206 100644
--- a/project.py
+++ b/project.py
@@ -126,7 +126,8 @@ class DownloadedChange(object):
                                                                 '--pretty=oneline',
                                                                 '--reverse',
                                                                 '--date-order',
-                                                          not_rev(self.base),
+                                                                not_rev(
+                                                                    self.base),
                                                                 self.commit,
                                                                 '--')
         return self._commit_cache
@@ -152,7 +153,8 @@ class ReviewableBranch(object):
                                                                 '--pretty=oneline',
                                                                 '--reverse',
                                                                 '--date-order',
-                                                          not_rev(self.base),
+                                                                not_rev(
+                                                                    self.base),
                                                                 R_HEADS + self.name,
                                                                 '--')
         return self._commit_cache
@@ -301,7 +303,8 @@ class _LinkFile(object):
             else:
                 absSrcFiles = glob.glob(absSrc)
                 for absSrcFile in absSrcFiles:
-          # Create a releative path from source dir to destination dir
+                    # Create a releative path from source dir to destination
+                    # dir
                     absSrcDir = os.path.dirname(absSrcFile)
                     relSrcDir = os.path.relpath(absSrcDir, absDestDir)
 
@@ -499,7 +502,8 @@ class RepoHook(object):
 
     def _ManifestUrlHasSecureScheme(self):
         """Check if the URI for the manifest is a secure transport."""
-    secure_schemes = ('file', 'https', 'ssh', 'persistent-https', 'sso', 'rpc')
+        secure_schemes = ('file', 'https', 'ssh',
+                          'persistent-https', 'sso', 'rpc')
         parse_results = urllib.parse.urlparse(self._manifest_url)
         return parse_results.scheme in secure_schemes
 
@@ -567,7 +571,8 @@ class RepoHook(object):
 
             # Running the script should have defined a main() function.
             if 'main' not in context:
-        raise HookError('Missing main() in: "%s"' % self._script_fullpath)
+                raise HookError('Missing main() in: "%s"' %
+                                self._script_fullpath)
 
             # Add 'hook_should_take_kwargs' to the arguments to be passed to main.
             # We don't actually want hooks to define their main with this argument--
@@ -575,7 +580,8 @@ class RepoHook(object):
             # For instance, a pre-upload hook should be defined like:
             #   def main(project_list, **kwargs):
             #
-      # This allows us to later expand the API without breaking old hooks.
+            # This allows us to later expand the API without breaking old
+            # hooks.
             kwargs = kwargs.copy()
             kwargs['hook_should_take_kwargs'] = True
 
@@ -617,7 +623,8 @@ class RepoHook(object):
 
         # Bail with a nice error if we can't find the hook.
         if not os.path.isfile(self._script_fullpath):
-      raise HookError('Couldn\'t find repo hook: "%s"' % self._script_fullpath)
+            raise HookError('Couldn\'t find repo hook: "%s"' %
+                            self._script_fullpath)
 
         # Make sure the user is OK with running the hook.
         if (not user_allows_all_hooks) and (not self._CheckForHookApproval()):
@@ -1267,7 +1274,8 @@ class Project(object):
         if self.clone_depth:
             depth = self.clone_depth
         else:
-      depth = self.manifest.manifestProject.config.GetString('repo.depth')
+            depth = self.manifest.manifestProject.config.GetString(
+                'repo.depth')
 
         need_to_fetch = not (optimized_fetch and
                              (ID_RE.match(self.revisionExpr) and
@@ -1502,7 +1510,8 @@ class Project(object):
         # make src relative path to dest
         absdestdir = os.path.dirname(absdest)
         relsrc = os.path.relpath(os.path.join(self.worktree, src), absdestdir)
-    self.linkfiles.append(_LinkFile(self.worktree, src, dest, relsrc, absdest))
+        self.linkfiles.append(
+            _LinkFile(self.worktree, src, dest, relsrc, absdest))
 
     def AddAnnotation(self, name, value, keep):
         self.annotations.append(_Annotation(name, value, keep))
@@ -2007,7 +2016,8 @@ class Project(object):
         spec = []
         if not current_branch_only:
             # Fetch whole repo
-      spec.append(str((u'+refs/heads/*:') + remote.ToLocal('refs/heads/*')))
+            spec.append(str((u'+refs/heads/*:') +
+                            remote.ToLocal('refs/heads/*')))
         elif tag_name is not None:
             spec.append('tag')
             spec.append(tag_name)
@@ -2024,7 +2034,8 @@ class Project(object):
                 if branch is not None and branch.strip():
                     if not branch.startswith('refs/'):
                         branch = R_HEADS + branch
-          spec.append(str((u'+%s:' % branch) + remote.ToLocal(branch)))
+                    spec.append(
+                        str((u'+%s:' % branch) + remote.ToLocal(branch)))
         cmd.extend(spec)
 
         ok = False
@@ -2034,7 +2045,8 @@ class Project(object):
             if ret == 0:
                 ok = True
                 break
-      # If needed, run the 'git remote prune' the first time through the loop
+            # If needed, run the 'git remote prune' the first time through the
+            # loop
             elif (not _i and
                   "error:" in gitcmd.stderr and
                   "git remote prune" in gitcmd.stderr):
@@ -2047,7 +2059,8 @@ class Project(object):
             elif current_branch_only and is_sha1 and ret == 128:
                 # Exit code 128 means "couldn't find the ref you asked for"; if we're
                 # in sha1 mode, we just tried sync'ing from the upstream field; it
-        # doesn't exist, thus abort the optimization attempt and do a full sync.
+                # doesn't exist, thus abort the optimization attempt and do a
+                # full sync.
                 break
             elif ret < 0:
                 # Git died with a signal, exit immediately
@@ -2074,7 +2087,8 @@ class Project(object):
                                              initial=False, quiet=quiet, alt_dir=alt_dir,
                                              depth=None)
                 else:
-          # Avoid infinite recursion: sync all branches with depth set to None
+                    # Avoid infinite recursion: sync all branches with depth
+                    # set to None
                     return self._RemoteFetch(name=name, current_branch_only=False,
                                              initial=False, quiet=quiet, alt_dir=alt_dir,
                                              depth=None)
@@ -2105,7 +2119,8 @@ class Project(object):
             return False
 
         if not exist_dst:
-      exist_dst = self._FetchBundle(bundle_url, bundle_tmp, bundle_dst, quiet)
+            exist_dst = self._FetchBundle(
+                bundle_url, bundle_tmp, bundle_dst, quiet)
         if not exist_dst:
             return False
 
@@ -2184,7 +2199,8 @@ class Project(object):
                     return True
                 else:
                     if not quiet:
-            print("Invalid clone.bundle file; ignoring.", file=sys.stderr)
+                        print("Invalid clone.bundle file; ignoring.",
+                              file=sys.stderr)
                     return False
         except OSError:
             return False
@@ -2243,12 +2259,14 @@ class Project(object):
         init_git_dir = not os.path.exists(self.gitdir)
         init_obj_dir = not os.path.exists(self.objdir)
         try:
-      # Initialize the bare repository, which contains all of the objects.
+            # Initialize the bare repository, which contains all of the
+            # objects.
             if init_obj_dir:
                 os.makedirs(self.objdir)
                 self.bare_objdir.init()
 
-      # If we have a separate directory to hold refs, initialize it as well.
+            # If we have a separate directory to hold refs, initialize it as
+            # well.
             if self.objdir != self.gitdir:
                 if init_git_dir:
                     os.makedirs(self.gitdir)
@@ -2257,7 +2275,8 @@ class Project(object):
                     self._ReferenceGitDir(self.objdir, self.gitdir, share_refs=False,
                                           copy_all=True)
                 try:
-          self._CheckDirReference(self.objdir, self.gitdir, share_refs=False)
+                    self._CheckDirReference(
+                        self.objdir, self.gitdir, share_refs=False)
                 except GitError as e:
                     if force_sync:
                         print("Retrying clone after deleting %s" %
@@ -2301,7 +2320,8 @@ class Project(object):
                 for key in ['user.name', 'user.email']:
                     if m.Has(key, include_defaults=False):
                         self.config.SetString(key, m.GetString(key))
-        self.config.SetString('filter.lfs.smudge', 'git-lfs smudge --skip -- %f')
+                self.config.SetString(
+                    'filter.lfs.smudge', 'git-lfs smudge --skip -- %f')
                 if self.manifest.IsMirror:
                     self.config.SetString('core.bare', 'true')
                 else:
@@ -2344,7 +2364,8 @@ class Project(object):
                           self.relpath, name)
                     continue
             try:
-        os.symlink(os.path.relpath(stock_hook, os.path.dirname(dst)), dst)
+                os.symlink(os.path.relpath(
+                    stock_hook, os.path.dirname(dst)), dst)
             except OSError as e:
                 if e.errno == errno.EPERM:
                     raise GitError('filesystem must support symlinks')
@@ -2400,7 +2421,8 @@ class Project(object):
                 src = os.path.realpath(os.path.join(srcdir, name))
                 # Fail if the links are pointing to the wrong place
                 if src != dst:
-          _error('%s is different in %s vs %s', name, destdir, srcdir)
+                    _error('%s is different in %s vs %s',
+                           name, destdir, srcdir)
                     raise GitError('--force-sync not enabled; cannot overwrite a local '
                                    'work tree. If you\'re comfortable with the '
                                    'possibility of losing the work tree\'s git metadata,'
@@ -2484,7 +2506,8 @@ class Project(object):
                 raise e
 
             if init_dotgit:
-        _lwrite(os.path.join(dotgit, HEAD), '%s\n' % self.GetRevisionId())
+                _lwrite(os.path.join(dotgit, HEAD), '%s\n' %
+                        self.GetRevisionId())
 
                 cmd = ['read-tree', '--reset', '-u']
                 cmd.append('-v')
@@ -2528,7 +2551,8 @@ class Project(object):
                 cmd.append('--oneline')
 
             try:
-        log = GitCommand(self, cmd, capture_stdout=True, capture_stderr=True)
+                log = GitCommand(
+                    self, cmd, capture_stdout=True, capture_stderr=True)
                 if log.Wait() == 0:
                     return log.stdout
             except GitError:
diff --git a/subcmds/abandon.py b/subcmds/abandon.py
index 6f78da7..5d2048c 100644
--- a/subcmds/abandon.py
+++ b/subcmds/abandon.py
@@ -81,7 +83,8 @@ It is equivalent to "git branch -D <branchname>".
                 err_msg = "error: cannot abandon %s" % br
                 print(err_msg, file=sys.stderr)
                 for proj in err[br]:
-          print(' '*len(err_msg) + " | %s" % p.relpath, file=sys.stderr)
+                    print(' '*len(err_msg) + " | %s" %
+                          p.relpath, file=sys.stderr)
             sys.exit(1)
         elif not success:
             print('error: no project has local branch(es) : %s' % nb,
@@ -95,4 +98,5 @@ It is equivalent to "git branch -D <branchname>".
                 else:
                     result = "%s" % (
                       ('\n'+' '*width + '| ').join(p.relpath for p in success[br]))
-        print("%s%s| %s\n" % (br,' '*(width-len(br)), result),file=sys.stderr)
+                print("%s%s| %s\n" %
+                      (br, ' '*(width-len(br)), result), file=sys.stderr)
diff --git a/subcmds/diffmanifests.py b/subcmds/diffmanifests.py
index 751a202..fe6895a 100644
--- a/subcmds/diffmanifests.py
+++ b/subcmds/diffmanifests.py
@@ -183,9 +186,12 @@ synced and their revisions won't be found.
         self.printText = self.out.nofmt_printer('text')
         if opt.color:
             self.printProject = self.out.nofmt_printer('project', attr='bold')
-      self.printAdded = self.out.nofmt_printer('green', fg = 'green', attr = 'bold')
-      self.printRemoved = self.out.nofmt_printer('red', fg = 'red', attr = 'bold')
-      self.printRevision = self.out.nofmt_printer('revision', fg = 'yellow')
+            self.printAdded = self.out.nofmt_printer(
+                'green', fg='green', attr='bold')
+            self.printRemoved = self.out.nofmt_printer(
+                'red', fg='red', attr='bold')
+            self.printRevision = self.out.nofmt_printer(
+                'revision', fg='yellow')
         else:
             self.printProject = self.printAdded = self.printRemoved = self.printRevision = self.printText
 
@@ -201,4 +207,5 @@ synced and their revisions won't be found.
         if opt.raw:
             self._printRawDiff(diff)
         else:
-      self._printDiff(diff, color=opt.color, pretty_format=opt.pretty_format)
+            self._printDiff(diff, color=opt.color,
+                            pretty_format=opt.pretty_format)
diff --git a/subcmds/download.py b/subcmds/download.py
index a029462..911903d 100644
--- a/subcmds/download.py
+++ b/subcmds/download.py
@@ -82,7 +83,7 @@ makes it available in your project's local working directory.
                 continue
 
             if len(dl.commits) > 1:
-        print('[%s] %d/%d depends on %d unmerged changes:' \
+                print('[%s] %d/%d depends on %d unmerged changes:'
                       % (project.name, change_id, ps_id, len(dl.commits)),
                       file=sys.stderr)
                 for c in dl.commits:
@@ -91,7 +92,7 @@ makes it available in your project's local working directory.
                 try:
                     project._CherryPick(dl.commit)
                 except GitError:
-          print('[%s] Could not complete the cherry-pick of %s' \
+                    print('[%s] Could not complete the cherry-pick of %s'
                           % (project.name, dl.commit), file=sys.stderr)
                     sys.exit(1)
 
diff --git a/subcmds/gitc_init.py b/subcmds/gitc_init.py
index 2726eae..27823d0 100644
--- a/subcmds/gitc_init.py
+++ b/subcmds/gitc_init.py
@@ -61,7 +61,8 @@ use for this GITC client.
     def Execute(self, opt, args):
         gitc_client = gitc_utils.parse_clientdir(os.getcwd())
         if not gitc_client or (opt.gitc_client and gitc_client != opt.gitc_client):
-      print('fatal: Please update your repo command. See go/gitc for instructions.', file=sys.stderr)
+            print(
+                'fatal: Please update your repo command. See go/gitc for instructions.', file=sys.stderr)
             sys.exit(1)
         self.client_dir = os.path.join(gitc_utils.get_gitc_manifest_dir(),
                                        gitc_client)
diff --git a/subcmds/grep.py b/subcmds/grep.py
index dd391cf..ee2bf82 100644
--- a/subcmds/grep.py
+++ b/subcmds/grep.py
@@ -179,7 +181,8 @@ contain a line that matches both expressions:
         have_rev = False
         if opt.revision:
             if '--cached' in cmd_argv:
-        print('fatal: cannot combine --cached and --revision', file=sys.stderr)
+                print('fatal: cannot combine --cached and --revision',
+                      file=sys.stderr)
                 sys.exit(1)
             have_rev = True
             cmd_argv.extend(opt.revision)
diff --git a/subcmds/help.py b/subcmds/help.py
index 9bb4c8c..31c4577 100644
--- a/subcmds/help.py
+++ b/subcmds/help.py
@@ -168,7 +170,8 @@ Displays detailed usage information about a command.
             try:
                 cmd = self.commands[name]
             except KeyError:
-        print("repo: '%s' is not a repo command." % name, file=sys.stderr)
+                print("repo: '%s' is not a repo command." %
+                      name, file=sys.stderr)
                 sys.exit(1)
 
             cmd.manifest = self.manifest
diff --git a/subcmds/info.py b/subcmds/info.py
index ed196e9..8f07eba 100644
--- a/subcmds/info.py
+++ b/subcmds/info.py
@@ -118,7 +120,8 @@ class Info(PagedCommand):
         if not self.opt.local:
             project.Sync_NetworkHalf(quiet=True, current_branch_only=True)
 
-    logTarget = R_M + self.manifest.manifestProject.config.GetBranch("default").merge
+        logTarget = R_M + \
+            self.manifest.manifestProject.config.GetBranch("default").merge
 
         bareTmp = project.bare_git._bare
         project.bare_git._bare = False
diff --git a/subcmds/init.py b/subcmds/init.py
index 45d69b7..4f6eec8 100644
--- a/subcmds/init.py
+++ b/subcmds/init.py
@@ -161,12 +162,15 @@ to update the working directory files.
             # server where this git is located, so let's save that here.
             mirrored_manifest_git = None
             if opt.reference:
-        manifest_git_path = urllib.parse.urlparse(opt.manifest_url).path[1:]
-        mirrored_manifest_git = os.path.join(opt.reference, manifest_git_path)
+                manifest_git_path = urllib.parse.urlparse(
+                    opt.manifest_url).path[1:]
+                mirrored_manifest_git = os.path.join(
+                    opt.reference, manifest_git_path)
                 if not mirrored_manifest_git.endswith(".git"):
                     mirrored_manifest_git += ".git"
                 if not os.path.exists(mirrored_manifest_git):
-          mirrored_manifest_git = os.path.join(opt.reference + '/.repo/manifests.git')
+                    mirrored_manifest_git = os.path.join(
+                        opt.reference + '/.repo/manifests.git')
 
             m._InitGitDir(mirror_git=mirrored_manifest_git)
 
@@ -236,7 +240,8 @@ to update the working directory files.
             print('fatal: cannot obtain manifest %s' % r.url, file=sys.stderr)
 
             # Better delete the manifest git dir if we created it; otherwise next
-      # time (when user fixes problems) we won't go through the "is_new" logic.
+            # time (when user fixes problems) we won't go through the "is_new"
+            # logic.
             if is_new:
                 shutil.rmtree(m.gitdir)
             sys.exit(1)
@@ -353,7 +359,8 @@ to update the working directory files.
         Args:
           opt: Options from optparse.  We care about opt.depth.
         """
-    # Opt.depth will be non-None if user actually passed --depth to repo init.
+        # Opt.depth will be non-None if user actually passed --depth to repo
+        # init.
         if opt.depth is not None:
             if opt.depth > 0:
                 # Positive values will set the depth.
diff --git a/subcmds/start.py b/subcmds/start.py
index 290b689..b1627a6 100644
--- a/subcmds/start.py
+++ b/subcmds/start.py
@@ -60,7 +61,8 @@ revision specified in the manifest.
                                         missing_ok=bool(self.gitc_manifest))
 
         # This must happen after we find all_projects, since GetProjects may need
-    # the local directory, which will disappear once we save the GITC manifest.
+        # the local directory, which will disappear once we save the GITC
+        # manifest.
         if self.gitc_manifest:
             gitc_projects = self.GetProjects(projects, manifest=self.gitc_manifest,
                                              missing_ok=True)
diff --git a/subcmds/sync.py b/subcmds/sync.py
index bbb166c..9914c2b 100644
--- a/subcmds/sync.py
+++ b/subcmds/sync.py
@@ -324,7 +327,8 @@ later is required to fix a server side protocol bug.
 
                 if not success:
                     err_event.set()
-          print('error: Cannot fetch %s' % project.name, file=sys.stderr)
+                    print('error: Cannot fetch %s' %
+                          project.name, file=sys.stderr)
                     if opt.force_broken:
                         print('warn: --force-broken, continuing to sync',
                               file=sys.stderr)
@@ -336,7 +340,7 @@ later is required to fix a server side protocol bug.
             except _FetchError:
                 pass
             except Exception as e:
-        print('error: Cannot fetch %s (%s: %s)' \
+                print('error: Cannot fetch %s (%s: %s)'
                       % (project.name, type(e).__name__, str(e)), file=sys.stderr)
                 err_event.set()
                 raise
@@ -402,8 +406,10 @@ later is required to fix a server side protocol bug.
         gc_gitdirs = {}
         for project in projects:
             if len(project.manifest.GetProjectsWithName(project.name)) > 1:
-        print('Shared project %s found, disabling pruning.' % project.name)
-        project.bare_git.config('--replace-all', 'gc.pruneExpire', 'never')
+                print('Shared project %s found, disabling pruning.' %
+                      project.name)
+                project.bare_git.config(
+                    '--replace-all', 'gc.pruneExpire', 'never')
             gc_gitdirs[project.gitdir] = project.bare_git
 
         has_dash_c = git_require((1, 7, 2))
@@ -468,8 +474,10 @@ later is required to fix a server side protocol bug.
         try:
             shutil.rmtree(os.path.join(path, '.git'))
         except OSError:
-      print('Failed to remove %s' % os.path.join(path, '.git'), file=sys.stderr)
-      print('error: Failed to delete obsolete path %s' % path, file=sys.stderr)
+            print('Failed to remove %s' %
+                  os.path.join(path, '.git'), file=sys.stderr)
+            print('error: Failed to delete obsolete path %s' %
+                  path, file=sys.stderr)
             print('       remove manually, then run sync again', file=sys.stderr)
             return -1
 
@@ -482,7 +490,8 @@ later is required to fix a server side protocol bug.
                 try:
                     os.remove(os.path.join(root, f))
                 except OSError:
-          print('Failed to remove %s' % os.path.join(root, f), file=sys.stderr)
+                    print('Failed to remove %s' %
+                          os.path.join(root, f), file=sys.stderr)
                     failed = True
             dirs[:] = [d for d in dirs
                        if not os.path.lexists(os.path.join(root, d, '.git'))]
@@ -493,17 +502,20 @@ later is required to fix a server side protocol bug.
                 try:
                     os.remove(d)
                 except OSError:
-          print('Failed to remove %s' % os.path.join(root, d), file=sys.stderr)
+                    print('Failed to remove %s' %
+                          os.path.join(root, d), file=sys.stderr)
                     failed = True
             elif len(os.listdir(d)) == 0:
                 try:
                     os.rmdir(d)
                 except OSError:
-          print('Failed to remove %s' % os.path.join(root, d), file=sys.stderr)
+                    print('Failed to remove %s' %
+                          os.path.join(root, d), file=sys.stderr)
                     failed = True
                     continue
         if failed:
-      print('error: Failed to delete obsolete path %s' % path, file=sys.stderr)
+            print('error: Failed to delete obsolete path %s' %
+                  path, file=sys.stderr)
             print('       remove manually, then run sync again', file=sys.stderr)
             return -1
 
@@ -537,7 +549,8 @@ later is required to fix a server side protocol bug.
                 if not path:
                     continue
                 if path not in new_project_paths:
-          # If the path has already been deleted, we don't need to do it
+                    # If the path has already been deleted, we don't need to do
+                    # it
                     gitdir = os.path.join(self.manifest.topdir, path, '.git')
                     if os.path.exists(gitdir):
                         project = Project(
@@ -546,7 +559,8 @@ later is required to fix a server side protocol bug.
                                        remote=RemoteSpec('origin'),
                                        gitdir=gitdir,
                                        objdir=gitdir,
-                           worktree = os.path.join(self.manifest.topdir, path),
+                                       worktree=os.path.join(
+                                           self.manifest.topdir, path),
                                        relpath=path,
                                        revisionExpr='HEAD',
                                        revisionId=None,
@@ -630,16 +644,19 @@ later is required to fix a server side protocol bug.
                         pass
                     else:
                         try:
-              parse_result = urllib.parse.urlparse(manifest_server)
+                            parse_result = urllib.parse.urlparse(
+                                manifest_server)
                             if parse_result.hostname:
-                auth = info.authenticators(parse_result.hostname)
+                                auth = info.authenticators(
+                                    parse_result.hostname)
                                 if auth:
                                     username, _account, password = auth
                                 else:
                                     print('No credentials found for %s in .netrc'
                                           % parse_result.hostname, file=sys.stderr)
                         except netrc.NetrcParseError as e:
-              print('Error parsing .netrc file: %s' % e, file=sys.stderr)
+                            print('Error parsing .netrc file: %s' %
+                                  e, file=sys.stderr)
 
                 if (username and password):
                     manifest_server = manifest_server.replace('://', '://%s:%s@' %
@@ -651,7 +668,8 @@ later is required to fix a server side protocol bug.
                 manifest_server = manifest_server[len('persistent-'):]
 
             try:
-        server = xmlrpc.client.Server(manifest_server, transport=transport)
+                server = xmlrpc.client.Server(
+                    manifest_server, transport=transport)
                 if opt.smart_sync:
                     p = self.manifest.manifestProject
                     b = p.GetBranch(p.CurrentBranch)
@@ -662,13 +680,16 @@ later is required to fix a server side protocol bug.
                     env = os.environ.copy()
                     if 'SYNC_TARGET' in env:
                         target = env['SYNC_TARGET']
-            [success, manifest_str] = server.GetApprovedManifest(branch, target)
+                        [success, manifest_str] = server.GetApprovedManifest(
+                            branch, target)
                     elif 'TARGET_PRODUCT' in env and 'TARGET_BUILD_VARIANT' in env:
                         target = '%s-%s' % (env['TARGET_PRODUCT'],
                                             env['TARGET_BUILD_VARIANT'])
-            [success, manifest_str] = server.GetApprovedManifest(branch, target)
+                        [success, manifest_str] = server.GetApprovedManifest(
+                            branch, target)
                     else:
-            [success, manifest_str] = server.GetApprovedManifest(branch)
+                        [success, manifest_str] = server.GetApprovedManifest(
+                            branch)
                 else:
                     assert(opt.smart_tag)
                     [success, manifest_str] = server.GetManifest(opt.smart_tag)
@@ -748,8 +769,10 @@ later is required to fix a server side protocol bug.
                 gitc_projects = None
 
             if gitc_projects != [] and not opt.local_only:
-        print('Updating GITC client: %s' % self.gitc_manifest.gitc_client_name)
-        manifest = GitcManifest(self.repodir, self.gitc_manifest.gitc_client_name)
+                print('Updating GITC client: %s' %
+                      self.gitc_manifest.gitc_client_name)
+                manifest = GitcManifest(
+                    self.repodir, self.gitc_manifest.gitc_client_name)
                 if manifest_name:
                     manifest.Override(manifest_name)
                 else:
diff --git a/subcmds/upload.py b/subcmds/upload.py
index 1172dad..9c52acd 100644
--- a/subcmds/upload.py
+++ b/subcmds/upload.py
@@ -42,9 +43,11 @@ def _ConfirmManyUploads(multiple_branches=False):
         print('ATTENTION: You are uploading an unusually high number of commits.')
     print('YOU PROBABLY DO NOT MEAN TO DO THIS. (Did you rebase across '
           'branches?)')
-  answer = input("If you are sure you intend to do this, type 'yes': ").strip()
+    answer = input(
+        "If you are sure you intend to do this, type 'yes': ").strip()
     return answer == "yes"
 
+
 def _die(fmt, *args):
     msg = fmt % args
     print('error: %s' % msg, file=sys.stderr)
@@ -198,7 +203,8 @@ Gerrit Code Review:  http://code.google.com/p/gerrit/
             commit_list = branch.commits
 
             destination = opt.dest_branch or project.dest_branch or project.revisionExpr
-      print('Upload project %s/ to remote branch %s:' % (project.relpath, destination))
+            print('Upload project %s/ to remote branch %s:' %
+                  (project.relpath, destination))
             print('  branch %s (%2d commit%s, %s):' % (
                           name,
                           len(commit_list),
@@ -344,9 +350,11 @@ Gerrit Code Review:  http://code.google.com/p/gerrit/
                     key = 'review.%s.autoupload' % branch.project.remote.review
                     answer = branch.project.config.GetBoolean(key)
 
-          # if they want to auto upload, let's not ask because it could be automated
+                    # if they want to auto upload, let's not ask because it
+                    # could be automated
                     if answer is None:
-            sys.stdout.write('Uncommitted changes in ' + branch.project.name)
+                        sys.stdout.write(
+                            'Uncommitted changes in ' + branch.project.name)
                         sys.stdout.write(' (did you forget to amend?):\n')
                         sys.stdout.write('\n'.join(changes) + '\n')
                         sys.stdout.write('Continue uploading? (y/N) ')
@@ -357,14 +365,16 @@ Gerrit Code Review:  http://code.google.com/p/gerrit/
                             branch.error = 'User aborted'
                             continue
 
-        # Check if topic branches should be sent to the server during upload
+                # Check if topic branches should be sent to the server during
+                # upload
                 if opt.auto_topic is not True:
                     key = 'review.%s.uploadtopic' % branch.project.remote.review
                     opt.auto_topic = branch.project.config.GetBoolean(key)
 
                 destination = opt.dest_branch or branch.project.dest_branch
 
-        # Make sure our local branch is not setup to track a different remote branch
+                # Make sure our local branch is not setup to track a different
+                # remote branch
                 merge_branch = self._GetMergeBranch(branch.project)
                 if destination:
                     full_dest = 'refs/heads/%s' % destination
@@ -377,7 +387,8 @@ Gerrit Code Review:  http://code.google.com/p/gerrit/
                         branch.uploaded = False
                         continue
 
-        branch.UploadForReview(people, auto_topic=opt.auto_topic, draft=opt.draft, dest_branch=destination)
+                branch.UploadForReview(
+                    people, auto_topic=opt.auto_topic, draft=opt.draft, dest_branch=destination)
                 branch.uploaded = True
             except UploadError as e:
                 branch.error = e
@@ -395,8 +406,8 @@ Gerrit Code Review:  http://code.google.com/p/gerrit/
                     else:
                         fmt = '\n       (%s)'
                     print(('[FAILED] %-15s %-15s' + fmt) % (
-                 branch.project.relpath + '/', \
-                 branch.name, \
+                           branch.project.relpath + '/',
+                           branch.name,
                            str(branch.error)),
                           file=sys.stderr)
             print()
@@ -461,10 +472,12 @@ Gerrit Code Review:  http://code.google.com/p/gerrit/
         if not opt.bypass_hooks:
             hook = RepoHook('pre-upload', self.manifest.repo_hooks_project,
                             self.manifest.topdir,
-                      self.manifest.manifestProject.GetRemote('origin').url,
+                            self.manifest.manifestProject.GetRemote(
+                                'origin').url,
                             abort_if_user_denies=True)
             pending_proj_names = [project.name for (project, avail) in pending]
-      pending_worktrees = [project.worktree for (project, avail) in pending]
+            pending_worktrees = [
+                project.worktree for (project, avail) in pending]
             try:
                 hook.Run(opt.allow_all_hooks, project_list=pending_proj_names,
                          worktree_list=pending_worktrees)
diff --git a/tests/test_wrapper.py b/tests/test_wrapper.py
index fb32e38..e3fb9c5 100644
--- a/tests/test_wrapper.py
+++ b/tests/test_wrapper.py
@@ -54,7 +57,8 @@ class RepoWrapperUnitTest(unittest.TestCase):
         """
         self.wrapper.GITC_CONFIG_FILE = fixture('missing_gitc_config')
         self.assertEqual(self.wrapper.gitc_parse_clientdir('/something'), None)
-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/gitc/manifest-rw/test'), 'test')
+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
+            '/gitc/manifest-rw/test'), 'test')
 
     def test_gitc_parse_clientdir(self):
         """
@@ -62,14 +66,22 @@ class RepoWrapperUnitTest(unittest.TestCase):
         """
         self.wrapper.GITC_CONFIG_FILE = fixture('gitc_config')
         self.assertEqual(self.wrapper.gitc_parse_clientdir('/something'), None)
-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/gitc/manifest-rw/test'), 'test')
-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/gitc/manifest-rw/test/'), 'test')
-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/gitc/manifest-rw/test/extra'), 'test')
-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/test/usr/local/google/gitc/test'), 'test')
-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/test/usr/local/google/gitc/test/'), 'test')
-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/test/usr/local/google/gitc/test/extra'), 'test')
-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/gitc/manifest-rw/'), None)
-    self.assertEqual(self.wrapper.gitc_parse_clientdir('/test/usr/local/google/gitc/'), None)
+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
+            '/gitc/manifest-rw/test'), 'test')
+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
+            '/gitc/manifest-rw/test/'), 'test')
+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
+            '/gitc/manifest-rw/test/extra'), 'test')
+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
+            '/test/usr/local/google/gitc/test'), 'test')
+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
+            '/test/usr/local/google/gitc/test/'), 'test')
+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
+            '/test/usr/local/google/gitc/test/extra'), 'test')
+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
+            '/gitc/manifest-rw/'), None)
+        self.assertEqual(self.wrapper.gitc_parse_clientdir(
+            '/test/usr/local/google/gitc/'), None)
 
 if __name__ == '__main__':
     unittest.main()
```

## apply-patches-with-whitespace-changes.diff

Output of `git --no-pager diff --exit-code` :

```
diff --git a/README.md b/README.md
index e35f8e9..b4ff8f9 100644
--- a/README.md
+++ b/README.md
@@ -6,9 +6,9 @@ development workflow.  Repo is not meant to replace Git, only to make it
 easier to work with Git.  The repo command is an executable Python script
 that you can put anywhere in your path.
 
-* Homepage: https://code.google.com/p/git-repo/
-* Bug reports: https://code.google.com/p/git-repo/issues/
-* Source: https://code.google.com/p/git-repo/
-* Overview: https://source.android.com/source/developing.html
-* Docs: https://source.android.com/source/using-repo.html
-* [Submitting patches](./SUBMITTING_PATCHES.md)
+- Homepage: <https://code.google.com/p/git-repo/>
+- Bug reports: <https://code.google.com/p/git-repo/issues/>
+- Source: <https://code.google.com/p/git-repo/>
+- Overview: <https://source.android.com/source/developing.html>
+- Docs: <https://source.android.com/source/using-repo.html>
+- [Submitting patches](./SUBMITTING_PATCHES.md)
diff --git a/SUBMITTING_PATCHES.md b/SUBMITTING_PATCHES.md
index 07f7661..beeb73d 100644
--- a/SUBMITTING_PATCHES.md
+++ b/SUBMITTING_PATCHES.md
@@ -1,15 +1,14 @@
 # Short Version
 
- - Make small logical changes.
- - Provide a meaningful commit message.
- - Check for coding errors and style nits with pyflakes and flake8
- - Make sure all code is under the Apache License, 2.0.
- - Publish your changes for review.
- - Make corrections if requested.
- - Verify your changes on gerrit so they can be submitted.
-
-   `git push https://gerrit-review.googlesource.com/git-repo HEAD:refs/for/master`
+- Make small logical changes.
+- Provide a meaningful commit message.
+- Check for coding errors and style nits with pyflakes and flake8
+- Make sure all code is under the Apache License, 2.0.
+- Publish your changes for review.
+- Make corrections if requested.
+- Verify your changes on gerrit so they can be submitted.
 
+  `git push https://gerrit-review.googlesource.com/git-repo HEAD:refs/for/master`
 
 # Long Version
 
@@ -21,7 +20,6 @@ patch submission guidelines for the Linux kernel.
 However there are some differences, so please review and familiarize
 yourself with the following relevant bits.
 
-
 ## Make separate commits for logically separate changes.
 
 Unless your patch is really trivial, you should not be sending
@@ -35,14 +33,15 @@ Describe the technical detail of the change(s).
 If your description starts to get too long, that's a sign that you
 probably need to split up your commit to finer grained pieces.
 
-
 ## Check for coding errors and style nits with pyflakes and flake8
 
 ### Coding errors
 
 Run `pyflakes` on changed modules:
 
-    pyflakes file.py
+```
+pyflakes file.py
+```
 
 Ideally there should be no new errors or warnings introduced.
 
@@ -50,11 +49,11 @@ Ideally there should be no new errors or warnings introduced.
 
 Run `flake8` on changes modules:
 
-    flake8 file.py
+```
+flake8 file.py
+```
 
-Note that repo generally follows [Google's python style guide]
-(https://google.github.io/styleguide/pyguide.html) rather than [PEP 8]
-(https://www.python.org/dev/peps/pep-0008/), so it's possible that
+Note that repo generally follows [Google's python style guide](https://google.github.io/styleguide/pyguide.html) rather than [PEP 8](https://www.python.org/dev/peps/pep-0008/), so it's possible that
 the output of `flake8` will be quite noisy. It's not mandatory to
 avoid all warnings, but at least the maximum line length should be
 followed.
@@ -78,55 +77,58 @@ changes under the license covering each file *prior* to submitting
 your patch.  It is virtually impossible to remove a patch once it
 has been applied and pushed out.
 
-
 ## Sending your patches.
 
 Do not email your patches to anyone.
 
 Instead, login to the Gerrit Code Review tool at:
 
-  https://gerrit-review.googlesource.com/
+  <https://gerrit-review.googlesource.com/>
 
 Ensure you have completed one of the necessary contributor
 agreements, providing documentation to the project maintainers that
 they have right to redistribute your work under the Apache License:
 
-  https://gerrit-review.googlesource.com/#/settings/agreements
+  <https://gerrit-review.googlesource.com/#/settings/agreements>
 
 Ensure you have obtained an HTTP password to authenticate:
 
-  https://gerrit-review.googlesource.com/new-password
+  <https://gerrit-review.googlesource.com/new-password>
 
 Ensure that you have the local commit hook installed to automatically
 add a ChangeId to your commits:
 
-    curl -Lo `git rev-parse --git-dir`/hooks/commit-msg https://gerrit-review.googlesource.com/tools/hooks/commit-msg
-    chmod +x `git rev-parse --git-dir`/hooks/commit-msg
+```
+curl -Lo `git rev-parse --git-dir`/hooks/commit-msg https://gerrit-review.googlesource.com/tools/hooks/commit-msg
+chmod +x `git rev-parse --git-dir`/hooks/commit-msg
+```
 
 If you have already committed your changes you will need to amend the commit
 to get the ChangeId added.
 
-    git commit --amend
+```
+git commit --amend
+```
 
 Push your patches over HTTPS to the review server, possibly through
 a remembered remote to make this easier in the future:
 
-    git config remote.review.url https://gerrit-review.googlesource.com/git-repo
-    git config remote.review.push HEAD:refs/for/master
+```
+git config remote.review.url https://gerrit-review.googlesource.com/git-repo
+git config remote.review.push HEAD:refs/for/master
 
-    git push review
+git push review
+```
 
 You will be automatically emailed a copy of your commits, and any
 comments made by the project maintainers.
 
-
 ## Make changes if requested
 
 The project maintainer who reviews your changes might request changes to your
 commit. If you make the requested changes you will need to amend your commit
 and push it to the review server again.
 
-
 ## Verify your changes on gerrit
 
 After you receive a Code-Review+2 from the maintainer, select the Verified
diff --git a/color.py b/color.py
index 0218aab..2321e1c 100644
--- a/color.py
+++ b/color.py
@@ -40,173 +40,174 @@ RESET = "\033[m"
 
 
 def is_color(s):
-  return s in COLORS
+    return s in COLORS
 
 
 def is_attr(s):
-  return s in ATTRS
+    return s in ATTRS
 
 
 def _Color(fg=None, bg=None, attr=None):
-  fg = COLORS[fg]
-  bg = COLORS[bg]
-  attr = ATTRS[attr]
-
-  if attr >= 0 or fg >= 0 or bg >= 0:
-    need_sep = False
-    code = "\033["
-
-    if attr >= 0:
-      code += chr(ord('0') + attr)
-      need_sep = True
-
-    if fg >= 0:
-      if need_sep:
-        code += ';'
-      need_sep = True
-
-      if fg < 8:
-        code += '3%c' % (ord('0') + fg)
-      else:
-        code += '38;5;%d' % fg
-
-    if bg >= 0:
-      if need_sep:
-        code += ';'
-
-      if bg < 8:
-        code += '4%c' % (ord('0') + bg)
-      else:
-        code += '48;5;%d' % bg
-    code += 'm'
-  else:
-    code = ''
-  return code
+    fg = COLORS[fg]
+    bg = COLORS[bg]
+    attr = ATTRS[attr]
+
+    if attr >= 0 or fg >= 0 or bg >= 0:
+        need_sep = False
+        code = "\033["
+
+        if attr >= 0:
+            code += chr(ord('0') + attr)
+            need_sep = True
+
+        if fg >= 0:
+            if need_sep:
+                code += ';'
+            need_sep = True
+
+            if fg < 8:
+                code += '3%c' % (ord('0') + fg)
+            else:
+                code += '38;5;%d' % fg
+
+        if bg >= 0:
+            if need_sep:
+                code += ';'
+
+            if bg < 8:
+                code += '4%c' % (ord('0') + bg)
+            else:
+                code += '48;5;%d' % bg
+        code += 'm'
+    else:
+        code = ''
+    return code
 
 DEFAULT = None
 
 
 def SetDefaultColoring(state):
-  """Set coloring behavior to |state|.
+    """Set coloring behavior to |state|.
 
-  This is useful for overriding config options via the command line.
-  """
-  if state is None:
-    # Leave it alone -- return quick!
-    return
+    This is useful for overriding config options via the command line.
+    """
+    if state is None:
+        # Leave it alone -- return quick!
+        return
 
-  global DEFAULT
-  state = state.lower()
-  if state in ('auto',):
-    DEFAULT = state
-  elif state in ('always', 'yes', 'true', True):
-    DEFAULT = 'always'
-  elif state in ('never', 'no', 'false', False):
-    DEFAULT = 'never'
+    global DEFAULT
+    state = state.lower()
+    if state in ('auto',):
+        DEFAULT = state
+    elif state in ('always', 'yes', 'true', True):
+        DEFAULT = 'always'
+    elif state in ('never', 'no', 'false', False):
+        DEFAULT = 'never'
 
 
 class Coloring(object):
-  def __init__(self, config, section_type):
-    self._section = 'color.%s' % section_type
-    self._config = config
-    self._out = sys.stdout
-
-    on = DEFAULT
-    if on is None:
-      on = self._config.GetString(self._section)
-      if on is None:
-        on = self._config.GetString('color.ui')
-
-    if on == 'auto':
-      if pager.active or os.isatty(1):
-        self._on = True
-      else:
-        self._on = False
-    elif on in ('true', 'always'):
-      self._on = True
-    else:
-      self._on = False
 
-  def redirect(self, out):
-    self._out = out
+    def __init__(self, config, section_type):
+        self._section = 'color.%s' % section_type
+        self._config = config
+        self._out = sys.stdout
+
+        on = DEFAULT
+        if on is None:
+            on = self._config.GetString(self._section)
+            if on is None:
+                on = self._config.GetString('color.ui')
+
+        if on == 'auto':
+            if pager.active or os.isatty(1):
+                self._on = True
+            else:
+                self._on = False
+        elif on in ('true', 'always'):
+            self._on = True
+        else:
+            self._on = False
 
-  @property
-  def is_on(self):
-    return self._on
+    def redirect(self, out):
+        self._out = out
 
-  def write(self, fmt, *args):
-    self._out.write(fmt % args)
+    @property
+    def is_on(self):
+        return self._on
 
-  def flush(self):
-    self._out.flush()
+    def write(self, fmt, *args):
+        self._out.write(fmt % args)
 
-  def nl(self):
-    self._out.write('\n')
+    def flush(self):
+        self._out.flush()
 
-  def printer(self, opt=None, fg=None, bg=None, attr=None):
-    s = self
-    c = self.colorer(opt, fg, bg, attr)
+    def nl(self):
+        self._out.write('\n')
 
-    def f(fmt, *args):
-      s._out.write(c(fmt, *args))
-    return f
+    def printer(self, opt=None, fg=None, bg=None, attr=None):
+        s = self
+        c = self.colorer(opt, fg, bg, attr)
 
-  def nofmt_printer(self, opt=None, fg=None, bg=None, attr=None):
-    s = self
-    c = self.nofmt_colorer(opt, fg, bg, attr)
+        def f(fmt, *args):
+            s._out.write(c(fmt, *args))
+        return f
 
-    def f(fmt):
-      s._out.write(c(fmt))
-    return f
+    def nofmt_printer(self, opt=None, fg=None, bg=None, attr=None):
+        s = self
+        c = self.nofmt_colorer(opt, fg, bg, attr)
 
-  def colorer(self, opt=None, fg=None, bg=None, attr=None):
-    if self._on:
-      c = self._parse(opt, fg, bg, attr)
+        def f(fmt):
+            s._out.write(c(fmt))
+        return f
 
-      def f(fmt, *args):
-        output = fmt % args
-        return ''.join([c, output, RESET])
-      return f
-    else:
+    def colorer(self, opt=None, fg=None, bg=None, attr=None):
+        if self._on:
+            c = self._parse(opt, fg, bg, attr)
 
-      def f(fmt, *args):
-        return fmt % args
-      return f
+            def f(fmt, *args):
+                output = fmt % args
+                return ''.join([c, output, RESET])
+            return f
+        else:
 
-  def nofmt_colorer(self, opt=None, fg=None, bg=None, attr=None):
-    if self._on:
-      c = self._parse(opt, fg, bg, attr)
+            def f(fmt, *args):
+                return fmt % args
+            return f
 
-      def f(fmt):
-        return ''.join([c, fmt, RESET])
-      return f
-    else:
-      def f(fmt):
-        return fmt
-      return f
-
-  def _parse(self, opt, fg, bg, attr):
-    if not opt:
-      return _Color(fg, bg, attr)
-
-    v = self._config.GetString('%s.%s' % (self._section, opt))
-    if v is None:
-      return _Color(fg, bg, attr)
-
-    v = v.strip().lower()
-    if v == "reset":
-      return RESET
-    elif v == '':
-      return _Color(fg, bg, attr)
-
-    have_fg = False
-    for a in v.split(' '):
-      if is_color(a):
-        if have_fg:
-          bg = a
-        else:
-          fg = a
-      elif is_attr(a):
-        attr = a
+    def nofmt_colorer(self, opt=None, fg=None, bg=None, attr=None):
+        if self._on:
+            c = self._parse(opt, fg, bg, attr)
 
-    return _Color(fg, bg, attr)
+            def f(fmt):
+                return ''.join([c, fmt, RESET])
+            return f
+        else:
+            def f(fmt):
+                return fmt
+            return f
+
+    def _parse(self, opt, fg, bg, attr):
+        if not opt:
+            return _Color(fg, bg, attr)
+
+        v = self._config.GetString('%s.%s' % (self._section, opt))
+        if v is None:
+            return _Color(fg, bg, attr)
+
+        v = v.strip().lower()
+        if v == "reset":
+            return RESET
+        elif v == '':
+            return _Color(fg, bg, attr)
+
+        have_fg = False
+        for a in v.split(' '):
+            if is_color(a):
+                if have_fg:
+                    bg = a
+                else:
+                    fg = a
+            elif is_attr(a):
+                attr = a
+
+        return _Color(fg, bg, attr)
diff --git a/command.py b/command.py
index 2ff0a34..4977cce 100644
--- a/command.py
+++ b/command.py
@@ -24,196 +24,199 @@ from error import InvalidProjectGroupsError
 
 
 class Command(object):
-  """Base class for any command line action in repo.
-  """
-
-  common = False
-  manifest = None
-  _optparse = None
-
-  def WantPager(self, _opt):
-    return False
-
-  def ReadEnvironmentOptions(self, opts):
-    """ Set options from environment variables. """
-
-    env_options = self._RegisteredEnvironmentOptions()
-
-    for env_key, opt_key in env_options.items():
-      # Get the user-set option value if any
-      opt_value = getattr(opts, opt_key)
-
-      # If the value is set, it means the user has passed it as a command
-      # line option, and we should use that.  Otherwise we can try to set it
-      # with the value from the corresponding environment variable.
-      if opt_value is not None:
-        continue
-
-      env_value = os.environ.get(env_key)
-      if env_value is not None:
-        setattr(opts, opt_key, env_value)
-
-    return opts
-
-  @property
-  def OptionParser(self):
-    if self._optparse is None:
-      try:
-        me = 'repo %s' % self.NAME
-        usage = self.helpUsage.strip().replace('%prog', me)
-      except AttributeError:
-        usage = 'repo %s' % self.NAME
-      self._optparse = optparse.OptionParser(usage=usage)
-      self._Options(self._optparse)
-    return self._optparse
-
-  def _Options(self, p):
-    """Initialize the option parser.
+    """Base class for any command line action in repo.
     """
 
-  def _RegisteredEnvironmentOptions(self):
-    """Get options that can be set from environment variables.
-
-    Return a dictionary mapping environment variable name
-    to option key name that it can override.
-
-    Example: {'REPO_MY_OPTION': 'my_option'}
-
-    Will allow the option with key value 'my_option' to be set
-    from the value in the environment variable named 'REPO_MY_OPTION'.
-
-    Note: This does not work properly for options that are explicitly
-    set to None by the user, or options that are defined with a
-    default value other than None.
-
-    """
-    return {}
-
-  def Usage(self):
-    """Display usage and terminate.
-    """
-    self.OptionParser.print_usage()
-    sys.exit(1)
-
-  def Execute(self, opt, args):
-    """Perform the action, after option parsing is complete.
-    """
-    raise NotImplementedError
-
-  def _ResetPathToProjectMap(self, projects):
-    self._by_path = dict((p.worktree, p) for p in projects)
-
-  def _UpdatePathToProjectMap(self, project):
-    self._by_path[project.worktree] = project
-
-  def _GetProjectByPath(self, manifest, path):
-    project = None
-    if os.path.exists(path):
-      oldpath = None
-      while path and \
-            path != oldpath and \
-            path != manifest.topdir:
-        try:
-          project = self._by_path[path]
-          break
-        except KeyError:
-          oldpath = path
-          path = os.path.dirname(path)
-      if not project and path == manifest.topdir:
-        try:
-          project = self._by_path[path]
-        except KeyError:
-          pass
-    else:
-      try:
-        project = self._by_path[path]
-      except KeyError:
-        pass
-    return project
-
-  def GetProjects(self, args, manifest=None, groups='', missing_ok=False,
-                  submodules_ok=False):
-    """A list of projects that match the arguments.
-    """
-    if not manifest:
-      manifest = self.manifest
-    all_projects_list = manifest.projects
-    result = []
-
-    mp = manifest.manifestProject
-
-    if not groups:
-      groups = mp.config.GetString('manifest.groups')
-    if not groups:
-      groups = 'default,platform-' + platform.system().lower()
-    groups = [x for x in re.split(r'[,\s]+', groups) if x]
-
-    if not args:
-      derived_projects = {}
-      for project in all_projects_list:
-        if submodules_ok or project.sync_s:
-          derived_projects.update((p.name, p)
-                                  for p in project.GetDerivedSubprojects())
-      all_projects_list.extend(derived_projects.values())
-      for project in all_projects_list:
-        if (missing_ok or project.Exists) and project.MatchesGroups(groups):
-          result.append(project)
-    else:
-      self._ResetPathToProjectMap(all_projects_list)
-
-      for arg in args:
-        projects = manifest.GetProjectsWithName(arg)
-
-        if not projects:
-          path = os.path.abspath(arg).replace('\\', '/')
-          project = self._GetProjectByPath(manifest, path)
-
-          # If it's not a derived project, update path->project mapping and
-          # search again, as arg might actually point to a derived subproject.
-          if (project and not project.Derived and (submodules_ok or
-                                                   project.sync_s)):
-            search_again = False
-            for subproject in project.GetDerivedSubprojects():
-              self._UpdatePathToProjectMap(subproject)
-              search_again = True
-            if search_again:
-              project = self._GetProjectByPath(manifest, path) or project
-
-          if project:
-            projects = [project]
-
-        if not projects:
-          raise NoSuchProjectError(arg)
-
-        for project in projects:
-          if not missing_ok and not project.Exists:
-            raise NoSuchProjectError(arg)
-          if not project.MatchesGroups(groups):
-            raise InvalidProjectGroupsError(arg)
-
-        result.extend(projects)
-
-    def _getpath(x):
-      return x.relpath
-    result.sort(key=_getpath)
-    return result
-
-  def FindProjects(self, args, inverse=False):
-    result = []
-    patterns = [re.compile(r'%s' % a, re.IGNORECASE) for a in args]
-    for project in self.GetProjects(''):
-      for pattern in patterns:
-        match = pattern.search(project.name) or pattern.search(project.relpath)
-        if not inverse and match:
-          result.append(project)
-          break
-        if inverse and match:
-          break
-      else:
-        if inverse:
-          result.append(project)
-    result.sort(key=lambda project: project.relpath)
-    return result
+    common = False
+    manifest = None
+    _optparse = None
+
+    def WantPager(self, _opt):
+        return False
+
+    def ReadEnvironmentOptions(self, opts):
+        """ Set options from environment variables. """
+
+        env_options = self._RegisteredEnvironmentOptions()
+
+        for env_key, opt_key in env_options.items():
+            # Get the user-set option value if any
+            opt_value = getattr(opts, opt_key)
+
+            # If the value is set, it means the user has passed it as a command
+            # line option, and we should use that.  Otherwise we can try to set it
+            # with the value from the corresponding environment variable.
+            if opt_value is not None:
+                continue
+
+            env_value = os.environ.get(env_key)
+            if env_value is not None:
+                setattr(opts, opt_key, env_value)
+
+        return opts
+
+    @property
+    def OptionParser(self):
+        if self._optparse is None:
+            try:
+                me = 'repo %s' % self.NAME
+                usage = self.helpUsage.strip().replace('%prog', me)
+            except AttributeError:
+                usage = 'repo %s' % self.NAME
+            self._optparse = optparse.OptionParser(usage=usage)
+            self._Options(self._optparse)
+        return self._optparse
+
+    def _Options(self, p):
+        """Initialize the option parser.
+        """
+
+    def _RegisteredEnvironmentOptions(self):
+        """Get options that can be set from environment variables.
+
+        Return a dictionary mapping environment variable name
+        to option key name that it can override.
+
+        Example: {'REPO_MY_OPTION': 'my_option'}
+
+        Will allow the option with key value 'my_option' to be set
+        from the value in the environment variable named 'REPO_MY_OPTION'.
+
+        Note: This does not work properly for options that are explicitly
+        set to None by the user, or options that are defined with a
+        default value other than None.
+
+        """
+        return {}
+
+    def Usage(self):
+        """Display usage and terminate.
+        """
+        self.OptionParser.print_usage()
+        sys.exit(1)
+
+    def Execute(self, opt, args):
+        """Perform the action, after option parsing is complete.
+        """
+        raise NotImplementedError
+
+    def _ResetPathToProjectMap(self, projects):
+        self._by_path = dict((p.worktree, p) for p in projects)
+
+    def _UpdatePathToProjectMap(self, project):
+        self._by_path[project.worktree] = project
+
+    def _GetProjectByPath(self, manifest, path):
+        project = None
+        if os.path.exists(path):
+            oldpath = None
+            while path and \
+                    path != oldpath and \
+                    path != manifest.topdir:
+                try:
+                    project = self._by_path[path]
+                    break
+                except KeyError:
+                    oldpath = path
+                    path = os.path.dirname(path)
+            if not project and path == manifest.topdir:
+                try:
+                    project = self._by_path[path]
+                except KeyError:
+                    pass
+        else:
+            try:
+                project = self._by_path[path]
+            except KeyError:
+                pass
+        return project
+
+    def GetProjects(self, args, manifest=None, groups='', missing_ok=False,
+                    submodules_ok=False):
+        """A list of projects that match the arguments.
+        """
+        if not manifest:
+            manifest = self.manifest
+        all_projects_list = manifest.projects
+        result = []
+
+        mp = manifest.manifestProject
+
+        if not groups:
+            groups = mp.config.GetString('manifest.groups')
+        if not groups:
+            groups = 'default,platform-' + platform.system().lower()
+        groups = [x for x in re.split(r'[,\s]+', groups) if x]
+
+        if not args:
+            derived_projects = {}
+            for project in all_projects_list:
+                if submodules_ok or project.sync_s:
+                    derived_projects.update((p.name, p)
+                                            for p in project.GetDerivedSubprojects())
+            all_projects_list.extend(derived_projects.values())
+            for project in all_projects_list:
+                if (missing_ok or project.Exists) and project.MatchesGroups(groups):
+                    result.append(project)
+        else:
+            self._ResetPathToProjectMap(all_projects_list)
+
+            for arg in args:
+                projects = manifest.GetProjectsWithName(arg)
+
+                if not projects:
+                    path = os.path.abspath(arg).replace('\\', '/')
+                    project = self._GetProjectByPath(manifest, path)
+
+                    # If it's not a derived project, update path->project mapping and
+                    # search again, as arg might actually point to a derived
+                    # subproject.
+                    if (project and not project.Derived and (submodules_ok or
+                                                             project.sync_s)):
+                        search_again = False
+                        for subproject in project.GetDerivedSubprojects():
+                            self._UpdatePathToProjectMap(subproject)
+                            search_again = True
+                        if search_again:
+                            project = self._GetProjectByPath(
+                                manifest, path) or project
+
+                    if project:
+                        projects = [project]
+
+                if not projects:
+                    raise NoSuchProjectError(arg)
+
+                for project in projects:
+                    if not missing_ok and not project.Exists:
+                        raise NoSuchProjectError(arg)
+                    if not project.MatchesGroups(groups):
+                        raise InvalidProjectGroupsError(arg)
+
+                result.extend(projects)
+
+        def _getpath(x):
+            return x.relpath
+        result.sort(key=_getpath)
+        return result
+
+    def FindProjects(self, args, inverse=False):
+        result = []
+        patterns = [re.compile(r'%s' % a, re.IGNORECASE) for a in args]
+        for project in self.GetProjects(''):
+            for pattern in patterns:
+                match = pattern.search(
+                    project.name) or pattern.search(project.relpath)
+                if not inverse and match:
+                    result.append(project)
+                    break
+                if inverse and match:
+                    break
+            else:
+                if inverse:
+                    result.append(project)
+        result.sort(key=lambda project: project.relpath)
+        return result
 
 
 # pylint: disable=W0223
@@ -222,36 +225,38 @@ class Command(object):
 # is always implemented in classes derived from `InteractiveCommand` and
 # `PagedCommand`, this warning can be suppressed.
 class InteractiveCommand(Command):
-  """Command which requires user interaction on the tty and
-     must not run within a pager, even if the user asks to.
-  """
-  def WantPager(self, _opt):
-    return False
+    """Command which requires user interaction on the tty and
+       must not run within a pager, even if the user asks to.
+    """
+
+    def WantPager(self, _opt):
+        return False
 
 
 class PagedCommand(Command):
-  """Command which defaults to output in a pager, as its
-     display tends to be larger than one screen full.
-  """
-  def WantPager(self, _opt):
-    return True
+    """Command which defaults to output in a pager, as its
+       display tends to be larger than one screen full.
+    """
+
+    def WantPager(self, _opt):
+        return True
 
 # pylint: enable=W0223
 
 
 class MirrorSafeCommand(object):
-  """Command permits itself to run within a mirror,
-     and does not require a working directory.
-  """
+    """Command permits itself to run within a mirror,
+       and does not require a working directory.
+    """
 
 
 class GitcAvailableCommand(object):
-  """Command that requires GITC to be available, but does
-     not require the local client to be a GITC client.
-  """
+    """Command that requires GITC to be available, but does
+       not require the local client to be a GITC client.
+    """
 
 
 class GitcClientCommand(object):
-  """Command that requires the local client to be a GITC
-     client.
-  """
+    """Command that requires the local client to be a GITC
+       client.
+    """
diff --git a/editor.py b/editor.py
index 883a1a8..4bb6483 100644
--- a/editor.py
+++ b/editor.py
@@ -22,89 +22,90 @@ import tempfile
 
 from error import EditorError
 
+
 class Editor(object):
-  """Manages the user's preferred text editor."""
-
-  _editor = None
-  globalConfig = None
-
-  @classmethod
-  def _GetEditor(cls):
-    if cls._editor is None:
-      cls._editor = cls._SelectEditor()
-    return cls._editor
-
-  @classmethod
-  def _SelectEditor(cls):
-    e = os.getenv('GIT_EDITOR')
-    if e:
-      return e
-
-    if cls.globalConfig:
-      e = cls.globalConfig.GetString('core.editor')
-      if e:
-        return e
-
-    e = os.getenv('VISUAL')
-    if e:
-      return e
-
-    e = os.getenv('EDITOR')
-    if e:
-      return e
-
-    if os.getenv('TERM') == 'dumb':
-      print(
-"""No editor specified in GIT_EDITOR, core.editor, VISUAL or EDITOR.
+    """Manages the user's preferred text editor."""
+
+    _editor = None
+    globalConfig = None
+
+    @classmethod
+    def _GetEditor(cls):
+        if cls._editor is None:
+            cls._editor = cls._SelectEditor()
+        return cls._editor
+
+    @classmethod
+    def _SelectEditor(cls):
+        e = os.getenv('GIT_EDITOR')
+        if e:
+            return e
+
+        if cls.globalConfig:
+            e = cls.globalConfig.GetString('core.editor')
+            if e:
+                return e
+
+        e = os.getenv('VISUAL')
+        if e:
+            return e
+
+        e = os.getenv('EDITOR')
+        if e:
+            return e
+
+        if os.getenv('TERM') == 'dumb':
+            print(
+                """No editor specified in GIT_EDITOR, core.editor, VISUAL or EDITOR.
 Tried to fall back to vi but terminal is dumb.  Please configure at
 least one of these before using this command.""", file=sys.stderr)
-      sys.exit(1)
-
-    return 'vi'
-
-  @classmethod
-  def EditString(cls, data):
-    """Opens an editor to edit the given content.
-
-       Args:
-         data        : the text to edit
-
-      Returns:
-        new value of edited text; None if editing did not succeed
-    """
-    editor = cls._GetEditor()
-    if editor == ':':
-      return data
-
-    fd, path = tempfile.mkstemp()
-    try:
-      os.write(fd, data)
-      os.close(fd)
-      fd = None
-
-      if re.compile("^.*[$ \t'].*$").match(editor):
-        args = [editor + ' "$@"', 'sh']
-        shell = True
-      else:
-        args = [editor]
-        shell = False
-      args.append(path)
-
-      try:
-        rc = subprocess.Popen(args, shell=shell).wait()
-      except OSError as e:
-        raise EditorError('editor failed, %s: %s %s'
-          % (str(e), editor, path))
-      if rc != 0:
-        raise EditorError('editor failed with exit status %d: %s %s'
-          % (rc, editor, path))
-
-      fd2 = open(path)
-      try:
-        return fd2.read()
-      finally:
-        fd2.close()
-    finally:
-      if fd:
-        os.close(fd)
-      os.remove(path)
+            sys.exit(1)
+
+        return 'vi'
+
+    @classmethod
+    def EditString(cls, data):
+        """Opens an editor to edit the given content.
+
+           Args:
+             data        : the text to edit
+
+          Returns:
+            new value of edited text; None if editing did not succeed
+        """
+        editor = cls._GetEditor()
+        if editor == ':':
+            return data
+
+        fd, path = tempfile.mkstemp()
+        try:
+            os.write(fd, data)
+            os.close(fd)
+            fd = None
+
+            if re.compile("^.*[$ \t'].*$").match(editor):
+                args = [editor + ' "$@"', 'sh']
+                shell = True
+            else:
+                args = [editor]
+                shell = False
+            args.append(path)
+
+            try:
+                rc = subprocess.Popen(args, shell=shell).wait()
+            except OSError as e:
+                raise EditorError('editor failed, %s: %s %s'
+                                  % (str(e), editor, path))
+            if rc != 0:
+                raise EditorError('editor failed with exit status %d: %s %s'
+                                  % (rc, editor, path))
+
+            fd2 = open(path)
+            try:
+                return fd2.read()
+            finally:
+                fd2.close()
+        finally:
+            if fd:
+                os.close(fd)
+            os.remove(path)
diff --git a/error.py b/error.py
index f2a7c4e..dbf1a54 100644
--- a/error.py
+++ b/error.py
@@ -13,101 +13,119 @@
 # See the License for the specific language governing permissions and
 # limitations under the License.
 
+
 class ManifestParseError(Exception):
-  """Failed to parse the manifest file.
-  """
+    """Failed to parse the manifest file.
+    """
+
 
 class ManifestInvalidRevisionError(Exception):
-  """The revision value in a project is incorrect.
-  """
+    """The revision value in a project is incorrect.
+    """
+
 
 class NoManifestException(Exception):
-  """The required manifest does not exist.
-  """
-  def __init__(self, path, reason):
-    super(NoManifestException, self).__init__()
-    self.path = path
-    self.reason = reason
+    """The required manifest does not exist.
+    """
+
+    def __init__(self, path, reason):
+        super(NoManifestException, self).__init__()
+        self.path = path
+        self.reason = reason
+
+    def __str__(self):
+        return self.reason
 
-  def __str__(self):
-    return self.reason
 
 class EditorError(Exception):
-  """Unspecified error from the user's text editor.
-  """
-  def __init__(self, reason):
-    super(EditorError, self).__init__()
-    self.reason = reason
+    """Unspecified error from the user's text editor.
+    """
+
+    def __init__(self, reason):
+        super(EditorError, self).__init__()
+        self.reason = reason
+
+    def __str__(self):
+        return self.reason
 
-  def __str__(self):
-    return self.reason
 
 class GitError(Exception):
-  """Unspecified internal error from git.
-  """
-  def __init__(self, command):
-    super(GitError, self).__init__()
-    self.command = command
+    """Unspecified internal error from git.
+    """
+
+    def __init__(self, command):
+        super(GitError, self).__init__()
+        self.command = command
+
+    def __str__(self):
+        return self.command
 
-  def __str__(self):
-    return self.command
 
 class UploadError(Exception):
-  """A bundle upload to Gerrit did not succeed.
-  """
-  def __init__(self, reason):
-    super(UploadError, self).__init__()
-    self.reason = reason
+    """A bundle upload to Gerrit did not succeed.
+    """
+
+    def __init__(self, reason):
+        super(UploadError, self).__init__()
+        self.reason = reason
+
+    def __str__(self):
+        return self.reason
 
-  def __str__(self):
-    return self.reason
 
 class DownloadError(Exception):
-  """Cannot download a repository.
-  """
-  def __init__(self, reason):
-    super(DownloadError, self).__init__()
-    self.reason = reason
+    """Cannot download a repository.
+    """
+
+    def __init__(self, reason):
+        super(DownloadError, self).__init__()
+        self.reason = reason
+
+    def __str__(self):
+        return self.reason
 
-  def __str__(self):
-    return self.reason
 
 class NoSuchProjectError(Exception):
-  """A specified project does not exist in the work tree.
-  """
-  def __init__(self, name=None):
-    super(NoSuchProjectError, self).__init__()
-    self.name = name
+    """A specified project does not exist in the work tree.
+    """
+
+    def __init__(self, name=None):
+        super(NoSuchProjectError, self).__init__()
+        self.name = name
 
-  def __str__(self):
-    if self.name is None:
-      return 'in current directory'
-    return self.name
+    def __str__(self):
+        if self.name is None:
+            return 'in current directory'
+        return self.name
 
 
 class InvalidProjectGroupsError(Exception):
-  """A specified project is not suitable for the specified groups
-  """
-  def __init__(self, name=None):
-    super(InvalidProjectGroupsError, self).__init__()
-    self.name = name
+    """A specified project is not suitable for the specified groups
+    """
+
+    def __init__(self, name=None):
+        super(InvalidProjectGroupsError, self).__init__()
+        self.name = name
+
+    def __str__(self):
+        if self.name is None:
+            return 'in current directory'
+        return self.name
 
-  def __str__(self):
-    if self.name is None:
-      return 'in current directory'
-    return self.name
 
 class RepoChangedException(Exception):
-  """Thrown if 'repo sync' results in repo updating its internal
-     repo or manifest repositories.  In this special case we must
-     use exec to re-execute repo with the new code and manifest.
-  """
-  def __init__(self, extra_args=None):
-    super(RepoChangedException, self).__init__()
-    self.extra_args = extra_args or []
+    """Thrown if 'repo sync' results in repo updating its internal
+       repo or manifest repositories.  In this special case we must
+       use exec to re-execute repo with the new code and manifest.
+    """
+
+    def __init__(self, extra_args=None):
+        super(RepoChangedException, self).__init__()
+        self.extra_args = extra_args or []
+
 
 class HookError(Exception):
-  """Thrown if a 'repo-hook' could not be run.
+    """Thrown if a 'repo-hook' could not be run.
 
-  The common case is that the file wasn't present when we tried to run it.
-  """
+    The common case is that the file wasn't present when we tried to run it.
+    """
diff --git a/git_command.py b/git_command.py
index 9f7d293..e2d2d37 100644
--- a/git_command.py
+++ b/git_command.py
@@ -36,246 +36,262 @@ _ssh_proxy_path = None
 _ssh_sock_path = None
 _ssh_clients = []
 
+
 def ssh_sock(create=True):
-  global _ssh_sock_path
-  if _ssh_sock_path is None:
-    if not create:
-      return None
-    tmp_dir = '/tmp'
-    if not os.path.exists(tmp_dir):
-      tmp_dir = tempfile.gettempdir()
-    _ssh_sock_path = os.path.join(
-      tempfile.mkdtemp('', 'ssh-', tmp_dir),
-      'master-%r@%h:%p')
-  return _ssh_sock_path
+    global _ssh_sock_path
+    if _ssh_sock_path is None:
+        if not create:
+            return None
+        tmp_dir = '/tmp'
+        if not os.path.exists(tmp_dir):
+            tmp_dir = tempfile.gettempdir()
+        _ssh_sock_path = os.path.join(
+          tempfile.mkdtemp('', 'ssh-', tmp_dir),
+          'master-%r@%h:%p')
+    return _ssh_sock_path
+
 
 def _ssh_proxy():
-  global _ssh_proxy_path
-  if _ssh_proxy_path is None:
-    _ssh_proxy_path = os.path.join(
-      os.path.dirname(__file__),
-      'git_ssh')
-  return _ssh_proxy_path
+    global _ssh_proxy_path
+    if _ssh_proxy_path is None:
+        _ssh_proxy_path = os.path.join(
+          os.path.dirname(__file__),
+          'git_ssh')
+    return _ssh_proxy_path
+
 
 def _add_ssh_client(p):
-  _ssh_clients.append(p)
+    _ssh_clients.append(p)
+
 
 def _remove_ssh_client(p):
-  try:
-    _ssh_clients.remove(p)
-  except ValueError:
-    pass
+    try:
+        _ssh_clients.remove(p)
+    except ValueError:
+        pass
+
 
 def terminate_ssh_clients():
-  global _ssh_clients
-  for p in _ssh_clients:
-    try:
-      os.kill(p.pid, SIGTERM)
-      p.wait()
-    except OSError:
-      pass
-  _ssh_clients = []
+    global _ssh_clients
+    for p in _ssh_clients:
+        try:
+            os.kill(p.pid, SIGTERM)
+            p.wait()
+        except OSError:
+            pass
+    _ssh_clients = []
 
 _git_version = None
 
+
 class _sfd(object):
-  """select file descriptor class"""
-  def __init__(self, fd, dest, std_name):
-    assert std_name in ('stdout', 'stderr')
-    self.fd = fd
-    self.dest = dest
-    self.std_name = std_name
-  def fileno(self):
-    return self.fd.fileno()
+    """select file descriptor class"""
+
+    def __init__(self, fd, dest, std_name):
+        assert std_name in ('stdout', 'stderr')
+        self.fd = fd
+        self.dest = dest
+        self.std_name = std_name
+
+    def fileno(self):
+        return self.fd.fileno()
+
 
 class _GitCall(object):
-  def version(self):
-    p = GitCommand(None, ['--version'], capture_stdout=True)
-    if p.Wait() == 0:
-      if hasattr(p.stdout, 'decode'):
-        return p.stdout.decode('utf-8')
-      else:
-        return p.stdout
-    return None
-
-  def version_tuple(self):
-    global _git_version
-    if _git_version is None:
-      ver_str = git.version()
-      _git_version = Wrapper().ParseGitVersion(ver_str)
-      if _git_version is None:
-        print('fatal: "%s" unsupported' % ver_str, file=sys.stderr)
-        sys.exit(1)
-    return _git_version
-
-  def __getattr__(self, name):
-    name = name.replace('_','-')
-    def fun(*cmdv):
-      command = [name]
-      command.extend(cmdv)
-      return GitCommand(None, command).Wait() == 0
-    return fun
+
+    def version(self):
+        p = GitCommand(None, ['--version'], capture_stdout=True)
+        if p.Wait() == 0:
+            if hasattr(p.stdout, 'decode'):
+                return p.stdout.decode('utf-8')
+            else:
+                return p.stdout
+        return None
+
+    def version_tuple(self):
+        global _git_version
+        if _git_version is None:
+            ver_str = git.version()
+            _git_version = Wrapper().ParseGitVersion(ver_str)
+            if _git_version is None:
+                print('fatal: "%s" unsupported' % ver_str, file=sys.stderr)
+                sys.exit(1)
+        return _git_version
+
+    def __getattr__(self, name):
+        name = name.replace('_', '-')
+
+        def fun(*cmdv):
+            command = [name]
+            command.extend(cmdv)
+            return GitCommand(None, command).Wait() == 0
+        return fun
 git = _GitCall()
 
+
 def git_require(min_version, fail=False):
-  git_version = git.version_tuple()
-  if min_version <= git_version:
-    return True
-  if fail:
-    need = '.'.join(map(str, min_version))
-    print('fatal: git %s or later required' % need, file=sys.stderr)
-    sys.exit(1)
-  return False
+    git_version = git.version_tuple()
+    if min_version <= git_version:
+        return True
+    if fail:
+        need = '.'.join(map(str, min_version))
+        print('fatal: git %s or later required' % need, file=sys.stderr)
+        sys.exit(1)
+    return False
+
 
 def _setenv(env, name, value):
-  env[name] = value.encode()
+    env[name] = value.encode()
+
 
 class GitCommand(object):
-  def __init__(self,
-               project,
-               cmdv,
-               bare = False,
-               provide_stdin = False,
-               capture_stdout = False,
-               capture_stderr = False,
-               disable_editor = False,
-               ssh_proxy = False,
-               cwd = None,
-               gitdir = None):
-    env = os.environ.copy()
-
-    for key in [REPO_TRACE,
-              GIT_DIR,
-              'GIT_ALTERNATE_OBJECT_DIRECTORIES',
-              'GIT_OBJECT_DIRECTORY',
-              'GIT_WORK_TREE',
-              'GIT_GRAFT_FILE',
-              'GIT_INDEX_FILE']:
-      if key in env:
-        del env[key]
-
-    # If we are not capturing std* then need to print it.
-    self.tee = {'stdout': not capture_stdout, 'stderr': not capture_stderr}
-
-    if disable_editor:
-      _setenv(env, 'GIT_EDITOR', ':')
-    if ssh_proxy:
-      _setenv(env, 'REPO_SSH_SOCK', ssh_sock())
-      _setenv(env, 'GIT_SSH', _ssh_proxy())
-    if 'http_proxy' in env and 'darwin' == sys.platform:
-      s = "'http.proxy=%s'" % (env['http_proxy'],)
-      p = env.get('GIT_CONFIG_PARAMETERS')
-      if p is not None:
-        s = p + ' ' + s
-      _setenv(env, 'GIT_CONFIG_PARAMETERS', s)
-    if 'GIT_ALLOW_PROTOCOL' not in env:
-      _setenv(env, 'GIT_ALLOW_PROTOCOL',
-              'file:git:http:https:ssh:persistent-http:persistent-https:sso:rpc')
-
-    if project:
-      if not cwd:
-        cwd = project.worktree
-      if not gitdir:
-        gitdir = project.gitdir
-
-    command = [GIT]
-    if bare:
-      if gitdir:
-        _setenv(env, GIT_DIR, gitdir)
-      cwd = None
-    command.append(cmdv[0])
-    # Need to use the --progress flag for fetch/clone so output will be
-    # displayed as by default git only does progress output if stderr is a TTY.
-    if sys.stderr.isatty() and cmdv[0] in ('fetch', 'clone'):
-      if '--progress' not in cmdv and '--quiet' not in cmdv:
-        command.append('--progress')
-    command.extend(cmdv[1:])
-
-    if provide_stdin:
-      stdin = subprocess.PIPE
-    else:
-      stdin = None
-
-    stdout = subprocess.PIPE
-    stderr = subprocess.PIPE
-
-    if IsTrace():
-      global LAST_CWD
-      global LAST_GITDIR
-
-      dbg = ''
-
-      if cwd and LAST_CWD != cwd:
-        if LAST_GITDIR or LAST_CWD:
-          dbg += '\n'
-        dbg += ': cd %s\n' % cwd
-        LAST_CWD = cwd
-
-      if GIT_DIR in env and LAST_GITDIR != env[GIT_DIR]:
-        if LAST_GITDIR or LAST_CWD:
-          dbg += '\n'
-        dbg += ': export GIT_DIR=%s\n' % env[GIT_DIR]
-        LAST_GITDIR = env[GIT_DIR]
-
-      dbg += ': '
-      dbg += ' '.join(command)
-      if stdin == subprocess.PIPE:
-        dbg += ' 0<|'
-      if stdout == subprocess.PIPE:
-        dbg += ' 1>|'
-      if stderr == subprocess.PIPE:
-        dbg += ' 2>|'
-      Trace('%s', dbg)
 
-    try:
-      p = subprocess.Popen(command,
-                           cwd = cwd,
-                           env = env,
-                           stdin = stdin,
-                           stdout = stdout,
-                           stderr = stderr)
-    except Exception as e:
-      raise GitError('%s: %s' % (command[1], e))
-
-    if ssh_proxy:
-      _add_ssh_client(p)
-
-    self.process = p
-    self.stdin = p.stdin
-
-  def Wait(self):
-    try:
-      p = self.process
-      rc = self._CaptureOutput()
-    finally:
-      _remove_ssh_client(p)
-    return rc
-
-  def _CaptureOutput(self):
-    p = self.process
-    s_in = [_sfd(p.stdout, sys.stdout, 'stdout'),
-            _sfd(p.stderr, sys.stderr, 'stderr')]
-    self.stdout = ''
-    self.stderr = ''
-
-    for s in s_in:
-      flags = fcntl.fcntl(s.fd, fcntl.F_GETFL)
-      fcntl.fcntl(s.fd, fcntl.F_SETFL, flags | os.O_NONBLOCK)
-
-    while s_in:
-      in_ready, _, _ = select.select(s_in, [], [])
-      for s in in_ready:
-        buf = s.fd.read(4096)
-        if not buf:
-          s_in.remove(s)
-          continue
-        if not hasattr(buf, 'encode'):
-          buf = buf.decode()
-        if s.std_name == 'stdout':
-          self.stdout += buf
+    def __init__(self,
+                 project,
+                 cmdv,
+                 bare=False,
+                 provide_stdin=False,
+                 capture_stdout=False,
+                 capture_stderr=False,
+                 disable_editor=False,
+                 ssh_proxy=False,
+                 cwd=None,
+                 gitdir=None):
+        env = os.environ.copy()
+
+        for key in [REPO_TRACE,
+                    GIT_DIR,
+                    'GIT_ALTERNATE_OBJECT_DIRECTORIES',
+                    'GIT_OBJECT_DIRECTORY',
+                    'GIT_WORK_TREE',
+                    'GIT_GRAFT_FILE',
+                    'GIT_INDEX_FILE']:
+            if key in env:
+                del env[key]
+
+        # If we are not capturing std* then need to print it.
+        self.tee = {'stdout': not capture_stdout, 'stderr': not capture_stderr}
+
+        if disable_editor:
+            _setenv(env, 'GIT_EDITOR', ':')
+        if ssh_proxy:
+            _setenv(env, 'REPO_SSH_SOCK', ssh_sock())
+            _setenv(env, 'GIT_SSH', _ssh_proxy())
+        if 'http_proxy' in env and 'darwin' == sys.platform:
+            s = "'http.proxy=%s'" % (env['http_proxy'],)
+            p = env.get('GIT_CONFIG_PARAMETERS')
+            if p is not None:
+                s = p + ' ' + s
+            _setenv(env, 'GIT_CONFIG_PARAMETERS', s)
+        if 'GIT_ALLOW_PROTOCOL' not in env:
+            _setenv(env, 'GIT_ALLOW_PROTOCOL',
+                    'file:git:http:https:ssh:persistent-http:persistent-https:sso:rpc')
+
+        if project:
+            if not cwd:
+                cwd = project.worktree
+            if not gitdir:
+                gitdir = project.gitdir
+
+        command = [GIT]
+        if bare:
+            if gitdir:
+                _setenv(env, GIT_DIR, gitdir)
+            cwd = None
+        command.append(cmdv[0])
+        # Need to use the --progress flag for fetch/clone so output will be
+        # displayed as by default git only does progress output if stderr is a
+        # TTY.
+        if sys.stderr.isatty() and cmdv[0] in ('fetch', 'clone'):
+            if '--progress' not in cmdv and '--quiet' not in cmdv:
+                command.append('--progress')
+        command.extend(cmdv[1:])
+
+        if provide_stdin:
+            stdin = subprocess.PIPE
         else:
-          self.stderr += buf
-        if self.tee[s.std_name]:
-          s.dest.write(buf)
-          s.dest.flush()
-    return p.wait()
+            stdin = None
+
+        stdout = subprocess.PIPE
+        stderr = subprocess.PIPE
+
+        if IsTrace():
+            global LAST_CWD
+            global LAST_GITDIR
+
+            dbg = ''
+
+            if cwd and LAST_CWD != cwd:
+                if LAST_GITDIR or LAST_CWD:
+                    dbg += '\n'
+                dbg += ': cd %s\n' % cwd
+                LAST_CWD = cwd
+
+            if GIT_DIR in env and LAST_GITDIR != env[GIT_DIR]:
+                if LAST_GITDIR or LAST_CWD:
+                    dbg += '\n'
+                dbg += ': export GIT_DIR=%s\n' % env[GIT_DIR]
+                LAST_GITDIR = env[GIT_DIR]
+
+            dbg += ': '
+            dbg += ' '.join(command)
+            if stdin == subprocess.PIPE:
+                dbg += ' 0<|'
+            if stdout == subprocess.PIPE:
+                dbg += ' 1>|'
+            if stderr == subprocess.PIPE:
+                dbg += ' 2>|'
+            Trace('%s', dbg)
+
+        try:
+            p = subprocess.Popen(command,
+                                 cwd=cwd,
+                                 env=env,
+                                 stdin=stdin,
+                                 stdout=stdout,
+                                 stderr=stderr)
+        except Exception as e:
+            raise GitError('%s: %s' % (command[1], e))
+
+        if ssh_proxy:
+            _add_ssh_client(p)
+
+        self.process = p
+        self.stdin = p.stdin
+
+    def Wait(self):
+        try:
+            p = self.process
+            rc = self._CaptureOutput()
+        finally:
+            _remove_ssh_client(p)
+        return rc
+
+    def _CaptureOutput(self):
+        p = self.process
+        s_in = [_sfd(p.stdout, sys.stdout, 'stdout'),
+                _sfd(p.stderr, sys.stderr, 'stderr')]
+        self.stdout = ''
+        self.stderr = ''
+
+        for s in s_in:
+            flags = fcntl.fcntl(s.fd, fcntl.F_GETFL)
+            fcntl.fcntl(s.fd, fcntl.F_SETFL, flags | os.O_NONBLOCK)
+
+        while s_in:
+            in_ready, _, _ = select.select(s_in, [], [])
+            for s in in_ready:
+                buf = s.fd.read(4096)
+                if not buf:
+                    s_in.remove(s)
+                    continue
+                if not hasattr(buf, 'encode'):
+                    buf = buf.decode()
+                if s.std_name == 'stdout':
+                    self.stdout += buf
+                else:
+                    self.stderr += buf
+                if self.tee[s.std_name]:
+                    s.dest.write(buf)
+                    s.dest.flush()
+        return p.wait()
diff --git a/git_config.py b/git_config.py
index e223678..9316f4f 100644
--- a/git_config.py
+++ b/git_config.py
@@ -23,362 +23,365 @@ import re
 import subprocess
 import sys
 try:
-  import threading as _threading
+    import threading as _threading
 except ImportError:
-  import dummy_threading as _threading
+    import dummy_threading as _threading
 import time
 
 from pyversion import is_python3
 if is_python3():
-  import urllib.request
-  import urllib.error
+    import urllib.request
+    import urllib.error
 else:
-  import urllib2
-  import imp
-  urllib = imp.new_module('urllib')
-  urllib.request = urllib2
-  urllib.error = urllib2
+    import urllib2
+    import imp
+    urllib = imp.new_module('urllib')
+    urllib.request = urllib2
+    urllib.error = urllib2
 
 from signal import SIGTERM
 from error import GitError, UploadError
 from trace import Trace
 if is_python3():
-  from http.client import HTTPException
+    from http.client import HTTPException
 else:
-  from httplib import HTTPException
+    from httplib import HTTPException
 
 from git_command import GitCommand
 from git_command import ssh_sock
 from git_command import terminate_ssh_clients
 
 R_HEADS = 'refs/heads/'
-R_TAGS  = 'refs/tags/'
+R_TAGS = 'refs/tags/'
 ID_RE = re.compile(r'^[0-9a-f]{40}$')
 
 REVIEW_CACHE = dict()
 
-def IsId(rev):
-  return ID_RE.match(rev)
 
-def _key(name):
-  parts = name.split('.')
-  if len(parts) < 2:
-    return name.lower()
-  parts[ 0] = parts[ 0].lower()
-  parts[-1] = parts[-1].lower()
-  return '.'.join(parts)
+def IsId(rev):
+    return ID_RE.match(rev)
 
-class GitConfig(object):
-  _ForUser = None
-
-  @classmethod
-  def ForUser(cls):
-    if cls._ForUser is None:
-      cls._ForUser = cls(configfile = os.path.expanduser('~/.gitconfig'))
-    return cls._ForUser
-
-  @classmethod
-  def ForRepository(cls, gitdir, defaults=None):
-    return cls(configfile = os.path.join(gitdir, 'config'),
-               defaults = defaults)
-
-  def __init__(self, configfile, defaults=None, jsonFile=None):
-    self.file = configfile
-    self.defaults = defaults
-    self._cache_dict = None
-    self._section_dict = None
-    self._remotes = {}
-    self._branches = {}
-
-    self._json = jsonFile
-    if self._json is None:
-      self._json = os.path.join(
-        os.path.dirname(self.file),
-        '.repo_' + os.path.basename(self.file) + '.json')
-
-  def Has(self, name, include_defaults = True):
-    """Return true if this configuration file has the key.
-    """
-    if _key(name) in self._cache:
-      return True
-    if include_defaults and self.defaults:
-      return self.defaults.Has(name, include_defaults = True)
-    return False
 
-  def GetBoolean(self, name):
-    """Returns a boolean from the configuration file.
-       None : The value was not defined, or is not a boolean.
-       True : The value was set to true or yes.
-       False: The value was set to false or no.
-    """
-    v = self.GetString(name)
-    if v is None:
-      return None
-    v = v.lower()
-    if v in ('true', 'yes'):
-      return True
-    if v in ('false', 'no'):
-      return False
-    return None
+def _key(name):
+    parts = name.split('.')
+    if len(parts) < 2:
+        return name.lower()
+    parts[0] = parts[0].lower()
+    parts[-1] = parts[-1].lower()
+    return '.'.join(parts)
 
-  def GetString(self, name, all_keys=False):
-    """Get the first value for a key, or None if it is not defined.
 
-       This configuration file is used first, if the key is not
-       defined or all_keys = True then the defaults are also searched.
-    """
-    try:
-      v = self._cache[_key(name)]
-    except KeyError:
-      if self.defaults:
-        return self.defaults.GetString(name, all_keys = all_keys)
-      v = []
-
-    if not all_keys:
-      if v:
-        return v[0]
-      return None
-
-    r = []
-    r.extend(v)
-    if self.defaults:
-      r.extend(self.defaults.GetString(name, all_keys = True))
-    return r
-
-  def SetString(self, name, value):
-    """Set the value(s) for a key.
-       Only this configuration file is modified.
-
-       The supplied value should be either a string,
-       or a list of strings (to store multiple values).
-    """
-    key = _key(name)
+class GitConfig(object):
+    _ForUser = None
+
+    @classmethod
+    def ForUser(cls):
+        if cls._ForUser is None:
+            cls._ForUser = cls(configfile=os.path.expanduser('~/.gitconfig'))
+        return cls._ForUser
+
+    @classmethod
+    def ForRepository(cls, gitdir, defaults=None):
+        return cls(configfile=os.path.join(gitdir, 'config'),
+                   defaults=defaults)
+
+    def __init__(self, configfile, defaults=None, jsonFile=None):
+        self.file = configfile
+        self.defaults = defaults
+        self._cache_dict = None
+        self._section_dict = None
+        self._remotes = {}
+        self._branches = {}
+
+        self._json = jsonFile
+        if self._json is None:
+            self._json = os.path.join(
+              os.path.dirname(self.file),
+              '.repo_' + os.path.basename(self.file) + '.json')
+
+    def Has(self, name, include_defaults=True):
+        """Return true if this configuration file has the key.
+        """
+        if _key(name) in self._cache:
+            return True
+        if include_defaults and self.defaults:
+            return self.defaults.Has(name, include_defaults=True)
+        return False
+
+    def GetBoolean(self, name):
+        """Returns a boolean from the configuration file.
+           None : The value was not defined, or is not a boolean.
+           True : The value was set to true or yes.
+           False: The value was set to false or no.
+        """
+        v = self.GetString(name)
+        if v is None:
+            return None
+        v = v.lower()
+        if v in ('true', 'yes'):
+            return True
+        if v in ('false', 'no'):
+            return False
+        return None
 
-    try:
-      old = self._cache[key]
-    except KeyError:
-      old = []
-
-    if value is None:
-      if old:
-        del self._cache[key]
-        self._do('--unset-all', name)
-
-    elif isinstance(value, list):
-      if len(value) == 0:
-        self.SetString(name, None)
-
-      elif len(value) == 1:
-        self.SetString(name, value[0])
-
-      elif old != value:
-        self._cache[key] = list(value)
-        self._do('--replace-all', name, value[0])
-        for i in range(1, len(value)):
-          self._do('--add', name, value[i])
-
-    elif len(old) != 1 or old[0] != value:
-      self._cache[key] = [value]
-      self._do('--replace-all', name, value)
-
-  def GetRemote(self, name):
-    """Get the remote.$name.* configuration values as an object.
-    """
-    try:
-      r = self._remotes[name]
-    except KeyError:
-      r = Remote(self, name)
-      self._remotes[r.name] = r
-    return r
-
-  def GetBranch(self, name):
-    """Get the branch.$name.* configuration values as an object.
-    """
-    try:
-      b = self._branches[name]
-    except KeyError:
-      b = Branch(self, name)
-      self._branches[b.name] = b
-    return b
-
-  def GetSubSections(self, section):
-    """List all subsection names matching $section.*.*
-    """
-    return self._sections.get(section, set())
+    def GetString(self, name, all_keys=False):
+        """Get the first value for a key, or None if it is not defined.
 
-  def HasSection(self, section, subsection = ''):
-    """Does at least one key in section.subsection exist?
-    """
-    try:
-      return subsection in self._sections[section]
-    except KeyError:
-      return False
+           This configuration file is used first, if the key is not
+           defined or all_keys = True then the defaults are also searched.
+        """
+        try:
+            v = self._cache[_key(name)]
+        except KeyError:
+            if self.defaults:
+                return self.defaults.GetString(name, all_keys=all_keys)
+            v = []
+
+        if not all_keys:
+            if v:
+                return v[0]
+            return None
+
+        r = []
+        r.extend(v)
+        if self.defaults:
+            r.extend(self.defaults.GetString(name, all_keys=True))
+        return r
+
+    def SetString(self, name, value):
+        """Set the value(s) for a key.
+           Only this configuration file is modified.
+
+           The supplied value should be either a string,
+           or a list of strings (to store multiple values).
+        """
+        key = _key(name)
 
-  def UrlInsteadOf(self, url):
-    """Resolve any url.*.insteadof references.
-    """
-    for new_url in self.GetSubSections('url'):
-      for old_url in self.GetString('url.%s.insteadof' % new_url, True):
-        if old_url is not None and url.startswith(old_url):
-          return new_url + url[len(old_url):]
-    return url
-
-  @property
-  def _sections(self):
-    d = self._section_dict
-    if d is None:
-      d = {}
-      for name in self._cache.keys():
-        p = name.split('.')
-        if 2 == len(p):
-          section = p[0]
-          subsect = ''
+        try:
+            old = self._cache[key]
+        except KeyError:
+            old = []
+
+        if value is None:
+            if old:
+                del self._cache[key]
+                self._do('--unset-all', name)
+
+        elif isinstance(value, list):
+            if len(value) == 0:
+                self.SetString(name, None)
+
+            elif len(value) == 1:
+                self.SetString(name, value[0])
+
+            elif old != value:
+                self._cache[key] = list(value)
+                self._do('--replace-all', name, value[0])
+                for i in range(1, len(value)):
+                    self._do('--add', name, value[i])
+
+        elif len(old) != 1 or old[0] != value:
+            self._cache[key] = [value]
+            self._do('--replace-all', name, value)
+
+    def GetRemote(self, name):
+        """Get the remote.$name.* configuration values as an object.
+        """
+        try:
+            r = self._remotes[name]
+        except KeyError:
+            r = Remote(self, name)
+            self._remotes[r.name] = r
+        return r
+
+    def GetBranch(self, name):
+        """Get the branch.$name.* configuration values as an object.
+        """
+        try:
+            b = self._branches[name]
+        except KeyError:
+            b = Branch(self, name)
+            self._branches[b.name] = b
+        return b
+
+    def GetSubSections(self, section):
+        """List all subsection names matching $section.*.*
+        """
+        return self._sections.get(section, set())
+
+    def HasSection(self, section, subsection=''):
+        """Does at least one key in section.subsection exist?
+        """
+        try:
+            return subsection in self._sections[section]
+        except KeyError:
+            return False
+
+    def UrlInsteadOf(self, url):
+        """Resolve any url.*.insteadof references.
+        """
+        for new_url in self.GetSubSections('url'):
+            for old_url in self.GetString('url.%s.insteadof' % new_url, True):
+                if old_url is not None and url.startswith(old_url):
+                    return new_url + url[len(old_url):]
+        return url
+
+    @property
+    def _sections(self):
+        d = self._section_dict
+        if d is None:
+            d = {}
+            for name in self._cache.keys():
+                p = name.split('.')
+                if 2 == len(p):
+                    section = p[0]
+                    subsect = ''
+                else:
+                    section = p[0]
+                    subsect = '.'.join(p[1:-1])
+                if section not in d:
+                    d[section] = set()
+                d[section].add(subsect)
+                self._section_dict = d
+        return d
+
+    @property
+    def _cache(self):
+        if self._cache_dict is None:
+            self._cache_dict = self._Read()
+        return self._cache_dict
+
+    def _Read(self):
+        d = self._ReadJson()
+        if d is None:
+            d = self._ReadGit()
+            self._SaveJson(d)
+        return d
+
+    def _ReadJson(self):
+        try:
+            if os.path.getmtime(self._json) \
+                    <= os.path.getmtime(self.file):
+                os.remove(self._json)
+                return None
+        except OSError:
+            return None
+        try:
+            Trace(': parsing %s', self.file)
+            fd = open(self._json)
+            try:
+                return json.load(fd)
+            finally:
+                fd.close()
+        except (IOError, ValueError):
+            os.remove(self._json)
+            return None
+
+    def _SaveJson(self, cache):
+        try:
+            fd = open(self._json, 'w')
+            try:
+                json.dump(cache, fd, indent=2)
+            finally:
+                fd.close()
+        except (IOError, TypeError):
+            if os.path.exists(self._json):
+                os.remove(self._json)
+
+    def _ReadGit(self):
+        """
+        Read configuration data from git.
+
+        This internal method populates the GitConfig cache.
+
+        """
+        c = {}
+        d = self._do('--null', '--list')
+        if d is None:
+            return c
+        for line in d.decode('utf-8').rstrip('\0').split('\0'):  # pylint: disable=W1401
+                                                                 # Backslash is not anomalous
+            if '\n' in line:
+                key, val = line.split('\n', 1)
+            else:
+                key = line
+                val = None
+
+            if key in c:
+                c[key].append(val)
+            else:
+                c[key] = [val]
+
+        return c
+
+    def _do(self, *args):
+        command = ['config', '--file', self.file]
+        command.extend(args)
+
+        p = GitCommand(None,
+                       command,
+                       capture_stdout=True,
+                       capture_stderr=True)
+        if p.Wait() == 0:
+            return p.stdout
         else:
-          section = p[0]
-          subsect = '.'.join(p[1:-1])
-        if section not in d:
-          d[section] = set()
-        d[section].add(subsect)
-        self._section_dict = d
-    return d
-
-  @property
-  def _cache(self):
-    if self._cache_dict is None:
-      self._cache_dict = self._Read()
-    return self._cache_dict
-
-  def _Read(self):
-    d = self._ReadJson()
-    if d is None:
-      d = self._ReadGit()
-      self._SaveJson(d)
-    return d
-
-  def _ReadJson(self):
-    try:
-      if os.path.getmtime(self._json) \
-      <= os.path.getmtime(self.file):
-        os.remove(self._json)
-        return None
-    except OSError:
-      return None
-    try:
-      Trace(': parsing %s', self.file)
-      fd = open(self._json)
-      try:
-        return json.load(fd)
-      finally:
-        fd.close()
-    except (IOError, ValueError):
-      os.remove(self._json)
-      return None
-
-  def _SaveJson(self, cache):
-    try:
-      fd = open(self._json, 'w')
-      try:
-        json.dump(cache, fd, indent=2)
-      finally:
-        fd.close()
-    except (IOError, TypeError):
-      if os.path.exists(self._json):
-        os.remove(self._json)
-
-  def _ReadGit(self):
-    """
-    Read configuration data from git.
-
-    This internal method populates the GitConfig cache.
-
-    """
-    c = {}
-    d = self._do('--null', '--list')
-    if d is None:
-      return c
-    for line in d.decode('utf-8').rstrip('\0').split('\0'):  # pylint: disable=W1401
-                                                             # Backslash is not anomalous
-      if '\n' in line:
-        key, val = line.split('\n', 1)
-      else:
-        key = line
-        val = None
-
-      if key in c:
-        c[key].append(val)
-      else:
-        c[key] = [val]
-
-    return c
-
-  def _do(self, *args):
-    command = ['config', '--file', self.file]
-    command.extend(args)
-
-    p = GitCommand(None,
-                   command,
-                   capture_stdout = True,
-                   capture_stderr = True)
-    if p.Wait() == 0:
-      return p.stdout
-    else:
-      GitError('git config %s: %s' % (str(args), p.stderr))
+            GitError('git config %s: %s' % (str(args), p.stderr))
 
 
 class RefSpec(object):
-  """A Git refspec line, split into its components:
-
-      forced:  True if the line starts with '+'
-      src:     Left side of the line
-      dst:     Right side of the line
-  """
-
-  @classmethod
-  def FromString(cls, rs):
-    lhs, rhs = rs.split(':', 2)
-    if lhs.startswith('+'):
-      lhs = lhs[1:]
-      forced = True
-    else:
-      forced = False
-    return cls(forced, lhs, rhs)
-
-  def __init__(self, forced, lhs, rhs):
-    self.forced = forced
-    self.src = lhs
-    self.dst = rhs
-
-  def SourceMatches(self, rev):
-    if self.src:
-      if rev == self.src:
-        return True
-      if self.src.endswith('/*') and rev.startswith(self.src[:-1]):
-        return True
-    return False
+    """A Git refspec line, split into its components:
 
-  def DestMatches(self, ref):
-    if self.dst:
-      if ref == self.dst:
-        return True
-      if self.dst.endswith('/*') and ref.startswith(self.dst[:-1]):
-        return True
-    return False
-
-  def MapSource(self, rev):
-    if self.src.endswith('/*'):
-      return self.dst[:-1] + rev[len(self.src) - 1:]
-    return self.dst
+        forced:  True if the line starts with '+'
+        src:     Left side of the line
+        dst:     Right side of the line
+    """
 
-  def __str__(self):
-    s = ''
-    if self.forced:
-      s += '+'
-    if self.src:
-      s += self.src
-    if self.dst:
-      s += ':'
-      s += self.dst
-    return s
+    @classmethod
+    def FromString(cls, rs):
+        lhs, rhs = rs.split(':', 2)
+        if lhs.startswith('+'):
+            lhs = lhs[1:]
+            forced = True
+        else:
+            forced = False
+        return cls(forced, lhs, rhs)
+
+    def __init__(self, forced, lhs, rhs):
+        self.forced = forced
+        self.src = lhs
+        self.dst = rhs
+
+    def SourceMatches(self, rev):
+        if self.src:
+            if rev == self.src:
+                return True
+            if self.src.endswith('/*') and rev.startswith(self.src[:-1]):
+                return True
+        return False
+
+    def DestMatches(self, ref):
+        if self.dst:
+            if ref == self.dst:
+                return True
+            if self.dst.endswith('/*') and ref.startswith(self.dst[:-1]):
+                return True
+        return False
+
+    def MapSource(self, rev):
+        if self.src.endswith('/*'):
+            return self.dst[:-1] + rev[len(self.src) - 1:]
+        return self.dst
+
+    def __str__(self):
+        s = ''
+        if self.forced:
+            s += '+'
+        if self.src:
+            s += self.src
+        if self.dst:
+            s += ':'
+            s += self.dst
+        return s
 
 
 _master_processes = []
@@ -386,383 +389,396 @@ _master_keys = set()
 _ssh_master = True
 _master_keys_lock = None
 
+
 def init_ssh():
-  """Should be called once at the start of repo to init ssh master handling.
+    """Should be called once at the start of repo to init ssh master handling.
+
+    At the moment, all we do is to create our lock.
+    """
+    global _master_keys_lock
+    assert _master_keys_lock is None, "Should only call init_ssh once"
+    _master_keys_lock = _threading.Lock()
 
-  At the moment, all we do is to create our lock.
-  """
-  global _master_keys_lock
-  assert _master_keys_lock is None, "Should only call init_ssh once"
-  _master_keys_lock = _threading.Lock()
 
 def _open_ssh(host, port=None):
-  global _ssh_master
-
-  # Acquire the lock.  This is needed to prevent opening multiple masters for
-  # the same host when we're running "repo sync -jN" (for N > 1) _and_ the
-  # manifest <remote fetch="ssh://xyz"> specifies a different host from the
-  # one that was passed to repo init.
-  _master_keys_lock.acquire()
-  try:
-
-    # Check to see whether we already think that the master is running; if we
-    # think it's already running, return right away.
-    if port is not None:
-      key = '%s:%s' % (host, port)
-    else:
-      key = host
-
-    if key in _master_keys:
-      return True
-
-    if not _ssh_master \
-    or 'GIT_SSH' in os.environ \
-    or sys.platform in ('win32', 'cygwin'):
-      # failed earlier, or cygwin ssh can't do this
-      #
-      return False
-
-    # We will make two calls to ssh; this is the common part of both calls.
-    command_base = ['ssh',
-                     '-o','ControlPath %s' % ssh_sock(),
-                     host]
-    if port is not None:
-      command_base[1:1] = ['-p', str(port)]
-
-    # Since the key wasn't in _master_keys, we think that master isn't running.
-    # ...but before actually starting a master, we'll double-check.  This can
-    # be important because we can't tell that that 'git@myhost.com' is the same
-    # as 'myhost.com' where "User git" is setup in the user's ~/.ssh/config file.
-    check_command = command_base + ['-O','check']
+    global _ssh_master
+
+    # Acquire the lock.  This is needed to prevent opening multiple masters for
+    # the same host when we're running "repo sync -jN" (for N > 1) _and_ the
+    # manifest <remote fetch="ssh://xyz"> specifies a different host from the
+    # one that was passed to repo init.
+    _master_keys_lock.acquire()
     try:
-      Trace(': %s', ' '.join(check_command))
-      check_process = subprocess.Popen(check_command,
-                                       stdout=subprocess.PIPE,
-                                       stderr=subprocess.PIPE)
-      check_process.communicate() # read output, but ignore it...
-      isnt_running = check_process.wait()
-
-      if not isnt_running:
-        # Our double-check found that the master _was_ infact running.  Add to
-        # the list of keys.
+
+        # Check to see whether we already think that the master is running; if we
+        # think it's already running, return right away.
+        if port is not None:
+            key = '%s:%s' % (host, port)
+        else:
+            key = host
+
+        if key in _master_keys:
+            return True
+
+        if not _ssh_master \
+                or 'GIT_SSH' in os.environ \
+                or sys.platform in ('win32', 'cygwin'):
+            # failed earlier, or cygwin ssh can't do this
+            #
+            return False
+
+        # We will make two calls to ssh; this is the common part of both calls.
+        command_base = ['ssh',
+                        '-o', 'ControlPath %s' % ssh_sock(),
+                        host]
+        if port is not None:
+            command_base[1:1] = ['-p', str(port)]
+
+        # Since the key wasn't in _master_keys, we think that master isn't running.
+        # ...but before actually starting a master, we'll double-check.  This can
+        # be important because we can't tell that that 'git@myhost.com' is the same
+        # as 'myhost.com' where "User git" is setup in the user's ~/.ssh/config
+        # file.
+        check_command = command_base + ['-O', 'check']
+        try:
+            Trace(': %s', ' '.join(check_command))
+            check_process = subprocess.Popen(check_command,
+                                             stdout=subprocess.PIPE,
+                                             stderr=subprocess.PIPE)
+            check_process.communicate()  # read output, but ignore it...
+            isnt_running = check_process.wait()
+
+            if not isnt_running:
+                # Our double-check found that the master _was_ infact running.  Add to
+                # the list of keys.
+                _master_keys.add(key)
+                return True
+        except Exception:
+            # Ignore excpetions.  We we will fall back to the normal command and print
+            # to the log there.
+            pass
+
+        command = command_base[:1] + \
+            ['-M', '-N'] + \
+            command_base[1:]
+        try:
+            Trace(': %s', ' '.join(command))
+            p = subprocess.Popen(command)
+        except Exception as e:
+            _ssh_master = False
+            print('\nwarn: cannot enable ssh control master for %s:%s\n%s'
+                  % (host, port, str(e)), file=sys.stderr)
+            return False
+
+        time.sleep(1)
+        ssh_died = (p.poll() is not None)
+        if ssh_died:
+            return False
+
+        _master_processes.append(p)
         _master_keys.add(key)
         return True
-    except Exception:
-      # Ignore excpetions.  We we will fall back to the normal command and print
-      # to the log there.
-      pass
-
-    command = command_base[:1] + \
-              ['-M', '-N'] + \
-              command_base[1:]
-    try:
-      Trace(': %s', ' '.join(command))
-      p = subprocess.Popen(command)
-    except Exception as e:
-      _ssh_master = False
-      print('\nwarn: cannot enable ssh control master for %s:%s\n%s'
-             % (host,port, str(e)), file=sys.stderr)
-      return False
-
-    time.sleep(1)
-    ssh_died = (p.poll() is not None)
-    if ssh_died:
-      return False
-
-    _master_processes.append(p)
-    _master_keys.add(key)
-    return True
-  finally:
-    _master_keys_lock.release()
+    finally:
+        _master_keys_lock.release()
+
 
 def close_ssh():
-  global _master_keys_lock
+    global _master_keys_lock
 
-  terminate_ssh_clients()
+    terminate_ssh_clients()
 
-  for p in _master_processes:
-    try:
-      os.kill(p.pid, SIGTERM)
-      p.wait()
-    except OSError:
-      pass
-  del _master_processes[:]
-  _master_keys.clear()
-
-  d = ssh_sock(create=False)
-  if d:
-    try:
-      os.rmdir(os.path.dirname(d))
-    except OSError:
-      pass
+    for p in _master_processes:
+        try:
+            os.kill(p.pid, SIGTERM)
+            p.wait()
+        except OSError:
+            pass
+    del _master_processes[:]
+    _master_keys.clear()
+
+    d = ssh_sock(create=False)
+    if d:
+        try:
+            os.rmdir(os.path.dirname(d))
+        except OSError:
+            pass
 
-  # We're done with the lock, so we can delete it.
-  _master_keys_lock = None
+    # We're done with the lock, so we can delete it.
+    _master_keys_lock = None
 
 URI_SCP = re.compile(r'^([^@:]*@?[^:/]{1,}):')
 URI_ALL = re.compile(r'^([a-z][a-z+-]*)://([^@/]*@?[^/]*)/')
 
+
 def GetSchemeFromUrl(url):
-  m = URI_ALL.match(url)
-  if m:
-    return m.group(1)
-  return None
+    m = URI_ALL.match(url)
+    if m:
+        return m.group(1)
+    return None
+
 
 @contextlib.contextmanager
 def GetUrlCookieFile(url, quiet):
-  if url.startswith('persistent-'):
-    try:
-      p = subprocess.Popen(
-          ['git-remote-persistent-https', '-print_config', url],
-          stdin=subprocess.PIPE, stdout=subprocess.PIPE,
-          stderr=subprocess.PIPE)
-      try:
-        cookieprefix = 'http.cookiefile='
-        proxyprefix = 'http.proxy='
-        cookiefile = None
-        proxy = None
-        for line in p.stdout:
-          line = line.strip()
-          if line.startswith(cookieprefix):
-            cookiefile = line[len(cookieprefix):]
-          if line.startswith(proxyprefix):
-            proxy = line[len(proxyprefix):]
-        # Leave subprocess open, as cookie file may be transient.
-        if cookiefile or proxy:
-          yield cookiefile, proxy
-          return
-      finally:
-        p.stdin.close()
-        if p.wait():
-          err_msg = p.stderr.read()
-          if ' -print_config' in err_msg:
-            pass  # Persistent proxy doesn't support -print_config.
-          elif not quiet:
-            print(err_msg, file=sys.stderr)
-    except OSError as e:
-      if e.errno == errno.ENOENT:
-        pass  # No persistent proxy.
-      raise
-  yield GitConfig.ForUser().GetString('http.cookiefile'), None
+    if url.startswith('persistent-'):
+        try:
+            p = subprocess.Popen(
+                ['git-remote-persistent-https', '-print_config', url],
+                stdin=subprocess.PIPE, stdout=subprocess.PIPE,
+                stderr=subprocess.PIPE)
+            try:
+                cookieprefix = 'http.cookiefile='
+                proxyprefix = 'http.proxy='
+                cookiefile = None
+                proxy = None
+                for line in p.stdout:
+                    line = line.strip()
+                    if line.startswith(cookieprefix):
+                        cookiefile = line[len(cookieprefix):]
+                    if line.startswith(proxyprefix):
+                        proxy = line[len(proxyprefix):]
+                # Leave subprocess open, as cookie file may be transient.
+                if cookiefile or proxy:
+                    yield cookiefile, proxy
+                    return
+            finally:
+                p.stdin.close()
+                if p.wait():
+                    err_msg = p.stderr.read()
+                    if ' -print_config' in err_msg:
+                        pass  # Persistent proxy doesn't support -print_config.
+                    elif not quiet:
+                        print(err_msg, file=sys.stderr)
+        except OSError as e:
+            if e.errno == errno.ENOENT:
+                pass  # No persistent proxy.
+            raise
+    yield GitConfig.ForUser().GetString('http.cookiefile'), None
+
 
 def _preconnect(url):
-  m = URI_ALL.match(url)
-  if m:
-    scheme = m.group(1)
-    host = m.group(2)
-    if ':' in host:
-      host, port = host.split(':')
-    else:
-      port = None
-    if scheme in ('ssh', 'git+ssh', 'ssh+git'):
-      return _open_ssh(host, port)
-    return False
+    m = URI_ALL.match(url)
+    if m:
+        scheme = m.group(1)
+        host = m.group(2)
+        if ':' in host:
+            host, port = host.split(':')
+        else:
+            port = None
+        if scheme in ('ssh', 'git+ssh', 'ssh+git'):
+            return _open_ssh(host, port)
+        return False
 
-  m = URI_SCP.match(url)
-  if m:
-    host = m.group(1)
-    return _open_ssh(host)
+    m = URI_SCP.match(url)
+    if m:
+        host = m.group(1)
+        return _open_ssh(host)
 
-  return False
+    return False
 
-class Remote(object):
-  """Configuration options related to a remote.
-  """
-  def __init__(self, config, name):
-    self._config = config
-    self.name = name
-    self.url = self._Get('url')
-    self.pushUrl = self._Get('pushurl')
-    self.review = self._Get('review')
-    self.projectname = self._Get('projectname')
-    self.fetch = list(map(RefSpec.FromString,
-                      self._Get('fetch', all_keys=True)))
-    self._review_url = None
-
-  def _InsteadOf(self):
-    globCfg = GitConfig.ForUser()
-    urlList = globCfg.GetSubSections('url')
-    longest = ""
-    longestUrl = ""
-
-    for url in urlList:
-      key = "url." + url + ".insteadOf"
-      insteadOfList = globCfg.GetString(key, all_keys=True)
-
-      for insteadOf in insteadOfList:
-        if self.url.startswith(insteadOf) \
-        and len(insteadOf) > len(longest):
-          longest = insteadOf
-          longestUrl = url
-
-    if len(longest) == 0:
-      return self.url
-
-    return self.url.replace(longest, longestUrl, 1)
-
-  def PreConnectFetch(self):
-    connectionUrl = self._InsteadOf()
-    return _preconnect(connectionUrl)
-
-  def ReviewUrl(self, userEmail):
-    if self._review_url is None:
-      if self.review is None:
-        return None
 
-      u = self.review
-      if u.startswith('persistent-'):
-        u = u[len('persistent-'):]
-      if u.split(':')[0] not in ('http', 'https', 'sso'):
-        u = 'http://%s' % u
-      if u.endswith('/Gerrit'):
-        u = u[:len(u) - len('/Gerrit')]
-      if u.endswith('/ssh_info'):
-        u = u[:len(u) - len('/ssh_info')]
-      if not u.endswith('/'):
-        u += '/'
-      http_url = u
-
-      if u in REVIEW_CACHE:
-        self._review_url = REVIEW_CACHE[u]
-      elif 'REPO_HOST_PORT_INFO' in os.environ:
-        host, port = os.environ['REPO_HOST_PORT_INFO'].split()
-        self._review_url = self._SshReviewUrl(userEmail, host, port)
-        REVIEW_CACHE[u] = self._review_url
-      elif u.startswith('sso:'):
-        self._review_url = u  # Assume it's right
-        REVIEW_CACHE[u] = self._review_url
-      else:
-        try:
-          info_url = u + 'ssh_info'
-          info = urllib.request.urlopen(info_url).read()
-          if info == 'NOT_AVAILABLE' or '<' in info:
-            # If `info` contains '<', we assume the server gave us some sort
-            # of HTML response back, like maybe a login page.
-            #
-            # Assume HTTP if SSH is not enabled or ssh_info doesn't look right.
-            self._review_url = http_url
-          else:
-            host, port = info.split()
-            self._review_url = self._SshReviewUrl(userEmail, host, port)
-        except urllib.error.HTTPError as e:
-          raise UploadError('%s: %s' % (self.review, str(e)))
-        except urllib.error.URLError as e:
-          raise UploadError('%s: %s' % (self.review, str(e)))
-        except HTTPException as e:
-          raise UploadError('%s: %s' % (self.review, e.__class__.__name__))
-
-        REVIEW_CACHE[u] = self._review_url
-    return self._review_url + self.projectname
-
-  def _SshReviewUrl(self, userEmail, host, port):
-    username = self._config.GetString('review.%s.username' % self.review)
-    if username is None:
-      username = userEmail.split('@')[0]
-    return 'ssh://%s@%s:%s/' % (username, host, port)
-
-  def ToLocal(self, rev):
-    """Convert a remote revision string to something we have locally.
+class Remote(object):
+    """Configuration options related to a remote.
     """
-    if self.name == '.' or IsId(rev):
-      return rev
 
-    if not rev.startswith('refs/'):
-      rev = R_HEADS + rev
+    def __init__(self, config, name):
+        self._config = config
+        self.name = name
+        self.url = self._Get('url')
+        self.pushUrl = self._Get('pushurl')
+        self.review = self._Get('review')
+        self.projectname = self._Get('projectname')
+        self.fetch = list(map(RefSpec.FromString,
+                              self._Get('fetch', all_keys=True)))
+        self._review_url = None
+
+    def _InsteadOf(self):
+        globCfg = GitConfig.ForUser()
+        urlList = globCfg.GetSubSections('url')
+        longest = ""
+        longestUrl = ""
+
+        for url in urlList:
+            key = "url." + url + ".insteadOf"
+            insteadOfList = globCfg.GetString(key, all_keys=True)
+
+            for insteadOf in insteadOfList:
+                if self.url.startswith(insteadOf) \
+                        and len(insteadOf) > len(longest):
+                    longest = insteadOf
+                    longestUrl = url
+
+        if len(longest) == 0:
+            return self.url
+
+        return self.url.replace(longest, longestUrl, 1)
+
+    def PreConnectFetch(self):
+        connectionUrl = self._InsteadOf()
+        return _preconnect(connectionUrl)
+
+    def ReviewUrl(self, userEmail):
+        if self._review_url is None:
+            if self.review is None:
+                return None
+
+            u = self.review
+            if u.startswith('persistent-'):
+                u = u[len('persistent-'):]
+            if u.split(':')[0] not in ('http', 'https', 'sso'):
+                u = 'http://%s' % u
+            if u.endswith('/Gerrit'):
+                u = u[:len(u) - len('/Gerrit')]
+            if u.endswith('/ssh_info'):
+                u = u[:len(u) - len('/ssh_info')]
+            if not u.endswith('/'):
+                u += '/'
+            http_url = u
+
+            if u in REVIEW_CACHE:
+                self._review_url = REVIEW_CACHE[u]
+            elif 'REPO_HOST_PORT_INFO' in os.environ:
+                host, port = os.environ['REPO_HOST_PORT_INFO'].split()
+                self._review_url = self._SshReviewUrl(userEmail, host, port)
+                REVIEW_CACHE[u] = self._review_url
+            elif u.startswith('sso:'):
+                self._review_url = u  # Assume it's right
+                REVIEW_CACHE[u] = self._review_url
+            else:
+                try:
+                    info_url = u + 'ssh_info'
+                    info = urllib.request.urlopen(info_url).read()
+                    if info == 'NOT_AVAILABLE' or '<' in info:
+                        # If `info` contains '<', we assume the server gave us some sort
+                        # of HTML response back, like maybe a login page.
+                        #
+                        # Assume HTTP if SSH is not enabled or ssh_info doesn't
+                        # look right.
+                        self._review_url = http_url
+                    else:
+                        host, port = info.split()
+                        self._review_url = self._SshReviewUrl(
+                            userEmail, host, port)
+                except urllib.error.HTTPError as e:
+                    raise UploadError('%s: %s' % (self.review, str(e)))
+                except urllib.error.URLError as e:
+                    raise UploadError('%s: %s' % (self.review, str(e)))
+                except HTTPException as e:
+                    raise UploadError('%s: %s' %
+                                      (self.review, e.__class__.__name__))
+
+                REVIEW_CACHE[u] = self._review_url
+        return self._review_url + self.projectname
+
+    def _SshReviewUrl(self, userEmail, host, port):
+        username = self._config.GetString('review.%s.username' % self.review)
+        if username is None:
+            username = userEmail.split('@')[0]
+        return 'ssh://%s@%s:%s/' % (username, host, port)
+
+    def ToLocal(self, rev):
+        """Convert a remote revision string to something we have locally.
+        """
+        if self.name == '.' or IsId(rev):
+            return rev
+
+        if not rev.startswith('refs/'):
+            rev = R_HEADS + rev
+
+        for spec in self.fetch:
+            if spec.SourceMatches(rev):
+                return spec.MapSource(rev)
+
+        if not rev.startswith(R_HEADS):
+            return rev
+
+        raise GitError('remote %s does not have %s' % (self.name, rev))
+
+    def WritesTo(self, ref):
+        """True if the remote stores to the tracking ref.
+        """
+        for spec in self.fetch:
+            if spec.DestMatches(ref):
+                return True
+        return False
+
+    def ResetFetch(self, mirror=False):
+        """Set the fetch refspec to its default value.
+        """
+        if mirror:
+            dst = 'refs/heads/*'
+        else:
+            dst = 'refs/remotes/%s/*' % self.name
+        self.fetch = [RefSpec(True, 'refs/heads/*', dst)]
+
+    def Save(self):
+        """Save this remote to the configuration.
+        """
+        self._Set('url', self.url)
+        if self.pushUrl is not None:
+            self._Set('pushurl', self.pushUrl + '/' + self.projectname)
+        else:
+            self._Set('pushurl', self.pushUrl)
+        self._Set('review', self.review)
+        self._Set('projectname', self.projectname)
+        self._Set('fetch', list(map(str, self.fetch)))
 
-    for spec in self.fetch:
-      if spec.SourceMatches(rev):
-        return spec.MapSource(rev)
+    def _Set(self, key, value):
+        key = 'remote.%s.%s' % (self.name, key)
+        return self._config.SetString(key, value)
 
-    if not rev.startswith(R_HEADS):
-      return rev
+    def _Get(self, key, all_keys=False):
+        key = 'remote.%s.%s' % (self.name, key)
+        return self._config.GetString(key, all_keys=all_keys)
 
-    raise GitError('remote %s does not have %s' % (self.name, rev))
 
-  def WritesTo(self, ref):
-    """True if the remote stores to the tracking ref.
-    """
-    for spec in self.fetch:
-      if spec.DestMatches(ref):
-        return True
-    return False
-
-  def ResetFetch(self, mirror=False):
-    """Set the fetch refspec to its default value.
-    """
-    if mirror:
-      dst = 'refs/heads/*'
-    else:
-      dst = 'refs/remotes/%s/*' % self.name
-    self.fetch = [RefSpec(True, 'refs/heads/*', dst)]
-
-  def Save(self):
-    """Save this remote to the configuration.
+class Branch(object):
+    """Configuration options related to a single branch.
     """
-    self._Set('url', self.url)
-    if self.pushUrl is not None:
-      self._Set('pushurl', self.pushUrl + '/' + self.projectname)
-    else:
-      self._Set('pushurl', self.pushUrl)
-    self._Set('review', self.review)
-    self._Set('projectname', self.projectname)
-    self._Set('fetch', list(map(str, self.fetch)))
 
-  def _Set(self, key, value):
-    key = 'remote.%s.%s' % (self.name, key)
-    return self._config.SetString(key, value)
+    def __init__(self, config, name):
+        self._config = config
+        self.name = name
+        self.merge = self._Get('merge')
 
-  def _Get(self, key, all_keys=False):
-    key = 'remote.%s.%s' % (self.name, key)
-    return self._config.GetString(key, all_keys = all_keys)
+        r = self._Get('remote')
+        if r:
+            self.remote = self._config.GetRemote(r)
+        else:
+            self.remote = None
+
+    @property
+    def LocalMerge(self):
+        """Convert the merge spec to a local name.
+        """
+        if self.remote and self.merge:
+            return self.remote.ToLocal(self.merge)
+        return None
 
+    def Save(self):
+        """Save this branch back into the configuration.
+        """
+        if self._config.HasSection('branch', self.name):
+            if self.remote:
+                self._Set('remote', self.remote.name)
+            else:
+                self._Set('remote', None)
+            self._Set('merge', self.merge)
 
-class Branch(object):
-  """Configuration options related to a single branch.
-  """
-  def __init__(self, config, name):
-    self._config = config
-    self.name = name
-    self.merge = self._Get('merge')
-
-    r = self._Get('remote')
-    if r:
-      self.remote = self._config.GetRemote(r)
-    else:
-      self.remote = None
-
-  @property
-  def LocalMerge(self):
-    """Convert the merge spec to a local name.
-    """
-    if self.remote and self.merge:
-      return self.remote.ToLocal(self.merge)
-    return None
-
-  def Save(self):
-    """Save this branch back into the configuration.
-    """
-    if self._config.HasSection('branch', self.name):
-      if self.remote:
-        self._Set('remote', self.remote.name)
-      else:
-        self._Set('remote', None)
-      self._Set('merge', self.merge)
-
-    else:
-      fd = open(self._config.file, 'a')
-      try:
-        fd.write('[branch "%s"]\n' % self.name)
-        if self.remote:
-          fd.write('\tremote = %s\n' % self.remote.name)
-        if self.merge:
-          fd.write('\tmerge = %s\n' % self.merge)
-      finally:
-        fd.close()
-
-  def _Set(self, key, value):
-    key = 'branch.%s.%s' % (self.name, key)
-    return self._config.SetString(key, value)
-
-  def _Get(self, key, all_keys=False):
-    key = 'branch.%s.%s' % (self.name, key)
-    return self._config.GetString(key, all_keys = all_keys)
+        else:
+            fd = open(self._config.file, 'a')
+            try:
+                fd.write('[branch "%s"]\n' % self.name)
+                if self.remote:
+                    fd.write('\tremote = %s\n' % self.remote.name)
+                if self.merge:
+                    fd.write('\tmerge = %s\n' % self.merge)
+            finally:
+                fd.close()
+
+    def _Set(self, key, value):
+        key = 'branch.%s.%s' % (self.name, key)
+        return self._config.SetString(key, value)
+
+    def _Get(self, key, all_keys=False):
+        key = 'branch.%s.%s' % (self.name, key)
+        return self._config.GetString(key, all_keys=all_keys)
diff --git a/git_refs.py b/git_refs.py
index 3c26606..a2e64a4 100644
--- a/git_refs.py
+++ b/git_refs.py
@@ -16,151 +16,152 @@
 import os
 from trace import Trace
 
-HEAD    = 'HEAD'
+HEAD = 'HEAD'
 R_HEADS = 'refs/heads/'
-R_TAGS  = 'refs/tags/'
-R_PUB   = 'refs/published/'
-R_M     = 'refs/remotes/m/'
+R_TAGS = 'refs/tags/'
+R_PUB = 'refs/published/'
+R_M = 'refs/remotes/m/'
 
 
 class GitRefs(object):
-  def __init__(self, gitdir):
-    self._gitdir = gitdir
-    self._phyref = None
-    self._symref = None
-    self._mtime = {}
-
-  @property
-  def all(self):
-    self._EnsureLoaded()
-    return self._phyref
-
-  def get(self, name):
-    try:
-      return self.all[name]
-    except KeyError:
-      return ''
-
-  def deleted(self, name):
-    if self._phyref is not None:
-      if name in self._phyref:
-        del self._phyref[name]
-
-      if name in self._symref:
-        del self._symref[name]
-
-      if name in self._mtime:
-        del self._mtime[name]
-
-  def symref(self, name):
-    try:
-      self._EnsureLoaded()
-      return self._symref[name]
-    except KeyError:
-      return ''
-
-  def _EnsureLoaded(self):
-    if self._phyref is None or self._NeedUpdate():
-      self._LoadAll()
-
-  def _NeedUpdate(self):
-    Trace(': scan refs %s', self._gitdir)
-
-    for name, mtime in self._mtime.items():
-      try:
-        if mtime != os.path.getmtime(os.path.join(self._gitdir, name)):
-          return True
-      except OSError:
-        return True
-    return False
-
-  def _LoadAll(self):
-    Trace(': load refs %s', self._gitdir)
-
-    self._phyref = {}
-    self._symref = {}
-    self._mtime = {}
-
-    self._ReadPackedRefs()
-    self._ReadLoose('refs/')
-    self._ReadLoose1(os.path.join(self._gitdir, HEAD), HEAD)
-
-    scan = self._symref
-    attempts = 0
-    while scan and attempts < 5:
-      scan_next = {}
-      for name, dest in scan.items():
-        if dest in self._phyref:
-          self._phyref[name] = self._phyref[dest]
+
+    def __init__(self, gitdir):
+        self._gitdir = gitdir
+        self._phyref = None
+        self._symref = None
+        self._mtime = {}
+
+    @property
+    def all(self):
+        self._EnsureLoaded()
+        return self._phyref
+
+    def get(self, name):
+        try:
+            return self.all[name]
+        except KeyError:
+            return ''
+
+    def deleted(self, name):
+        if self._phyref is not None:
+            if name in self._phyref:
+                del self._phyref[name]
+
+            if name in self._symref:
+                del self._symref[name]
+
+            if name in self._mtime:
+                del self._mtime[name]
+
+    def symref(self, name):
+        try:
+            self._EnsureLoaded()
+            return self._symref[name]
+        except KeyError:
+            return ''
+
+    def _EnsureLoaded(self):
+        if self._phyref is None or self._NeedUpdate():
+            self._LoadAll()
+
+    def _NeedUpdate(self):
+        Trace(': scan refs %s', self._gitdir)
+
+        for name, mtime in self._mtime.items():
+            try:
+                if mtime != os.path.getmtime(os.path.join(self._gitdir, name)):
+                    return True
+            except OSError:
+                return True
+        return False
+
+    def _LoadAll(self):
+        Trace(': load refs %s', self._gitdir)
+
+        self._phyref = {}
+        self._symref = {}
+        self._mtime = {}
+
+        self._ReadPackedRefs()
+        self._ReadLoose('refs/')
+        self._ReadLoose1(os.path.join(self._gitdir, HEAD), HEAD)
+
+        scan = self._symref
+        attempts = 0
+        while scan and attempts < 5:
+            scan_next = {}
+            for name, dest in scan.items():
+                if dest in self._phyref:
+                    self._phyref[name] = self._phyref[dest]
+                else:
+                    scan_next[name] = dest
+            scan = scan_next
+            attempts += 1
+
+    def _ReadPackedRefs(self):
+        path = os.path.join(self._gitdir, 'packed-refs')
+        try:
+            fd = open(path, 'r')
+            mtime = os.path.getmtime(path)
+        except IOError:
+            return
+        except OSError:
+            return
+        try:
+            for line in fd:
+                line = str(line)
+                if line[0] == '#':
+                    continue
+                if line[0] == '^':
+                    continue
+
+                line = line[:-1]
+                p = line.split(' ')
+                ref_id = p[0]
+                name = p[1]
+
+                self._phyref[name] = ref_id
+        finally:
+            fd.close()
+        self._mtime['packed-refs'] = mtime
+
+    def _ReadLoose(self, prefix):
+        base = os.path.join(self._gitdir, prefix)
+        for name in os.listdir(base):
+            p = os.path.join(base, name)
+            if os.path.isdir(p):
+                self._mtime[prefix] = os.path.getmtime(base)
+                self._ReadLoose(prefix + name + '/')
+            elif name.endswith('.lock'):
+                pass
+            else:
+                self._ReadLoose1(p, prefix + name)
+
+    def _ReadLoose1(self, path, name):
+        try:
+            fd = open(path, 'rb')
+        except IOError:
+            return
+
+        try:
+            try:
+                mtime = os.path.getmtime(path)
+                ref_id = fd.readline()
+            except (IOError, OSError):
+                return
+        finally:
+            fd.close()
+
+        try:
+            ref_id = ref_id.decode()
+        except AttributeError:
+            pass
+        if not ref_id:
+            return
+        ref_id = ref_id[:-1]
+
+        if ref_id.startswith('ref: '):
+            self._symref[name] = ref_id[5:]
         else:
-          scan_next[name] = dest
-      scan = scan_next
-      attempts += 1
-
-  def _ReadPackedRefs(self):
-    path = os.path.join(self._gitdir, 'packed-refs')
-    try:
-      fd = open(path, 'r')
-      mtime = os.path.getmtime(path)
-    except IOError:
-      return
-    except OSError:
-      return
-    try:
-      for line in fd:
-        line = str(line)
-        if line[0] == '#':
-          continue
-        if line[0] == '^':
-          continue
-
-        line = line[:-1]
-        p = line.split(' ')
-        ref_id = p[0]
-        name = p[1]
-
-        self._phyref[name] = ref_id
-    finally:
-      fd.close()
-    self._mtime['packed-refs'] = mtime
-
-  def _ReadLoose(self, prefix):
-    base = os.path.join(self._gitdir, prefix)
-    for name in os.listdir(base):
-      p = os.path.join(base, name)
-      if os.path.isdir(p):
-        self._mtime[prefix] = os.path.getmtime(base)
-        self._ReadLoose(prefix + name + '/')
-      elif name.endswith('.lock'):
-        pass
-      else:
-        self._ReadLoose1(p, prefix + name)
-
-  def _ReadLoose1(self, path, name):
-    try:
-      fd = open(path, 'rb')
-    except IOError:
-      return
-
-    try:
-      try:
-        mtime = os.path.getmtime(path)
-        ref_id = fd.readline()
-      except (IOError, OSError):
-        return
-    finally:
-      fd.close()
-
-    try:
-      ref_id = ref_id.decode()
-    except AttributeError:
-      pass
-    if not ref_id:
-      return
-    ref_id = ref_id[:-1]
-
-    if ref_id.startswith('ref: '):
-      self._symref[name] = ref_id[5:]
-    else:
-      self._phyref[name] = ref_id
-    self._mtime[name] = mtime
+            self._phyref[name] = ref_id
+        self._mtime[name] = mtime
diff --git a/gitc_utils.py b/gitc_utils.py
index 0d4a5c3..dd66670 100644
--- a/gitc_utils.py
+++ b/gitc_utils.py
@@ -28,127 +28,133 @@ from error import ManifestParseError
 
 NUM_BATCH_RETRIEVE_REVISIONID = 32
 
+
 def get_gitc_manifest_dir():
-  return wrapper.Wrapper().get_gitc_manifest_dir()
+    return wrapper.Wrapper().get_gitc_manifest_dir()
+
 
 def parse_clientdir(gitc_fs_path):
-  return wrapper.Wrapper().gitc_parse_clientdir(gitc_fs_path)
+    return wrapper.Wrapper().gitc_parse_clientdir(gitc_fs_path)
+
 
 def _set_project_revisions(projects):
-  """Sets the revisionExpr for a list of projects.
-
-  Because of the limit of open file descriptors allowed, length of projects
-  should not be overly large. Recommend calling this function multiple times
-  with each call not exceeding NUM_BATCH_RETRIEVE_REVISIONID projects.
-
-  @param projects: List of project objects to set the revionExpr for.
-  """
-  # Retrieve the commit id for each project based off of it's current
-  # revisionExpr and it is not already a commit id.
-  project_gitcmds = [(
-      project, git_command.GitCommand(None,
-                                      ['ls-remote',
-                                       project.remote.url,
-                                       project.revisionExpr],
-                                      capture_stdout=True, cwd='/tmp'))
-      for project in projects if not git_config.IsId(project.revisionExpr)]
-  for proj, gitcmd in project_gitcmds:
-    if gitcmd.Wait():
-      print('FATAL: Failed to retrieve revisionExpr for %s' % proj)
-      sys.exit(1)
-    revisionExpr = gitcmd.stdout.split('\t')[0]
-    if not revisionExpr:
-      raise(ManifestParseError('Invalid SHA-1 revision project %s (%s)' %
-                               (proj.remote.url, proj.revisionExpr)))
-    proj.revisionExpr = revisionExpr
+    """Sets the revisionExpr for a list of projects.
+
+    Because of the limit of open file descriptors allowed, length of projects
+    should not be overly large. Recommend calling this function multiple times
+    with each call not exceeding NUM_BATCH_RETRIEVE_REVISIONID projects.
+
+    @param projects: List of project objects to set the revionExpr for.
+    """
+    # Retrieve the commit id for each project based off of it's current
+    # revisionExpr and it is not already a commit id.
+    project_gitcmds = [(
+        project, git_command.GitCommand(None,
+                                        ['ls-remote',
+                                         project.remote.url,
+                                         project.revisionExpr],
+                                        capture_stdout=True, cwd='/tmp'))
+                       for project in projects if not git_config.IsId(project.revisionExpr)]
+    for proj, gitcmd in project_gitcmds:
+        if gitcmd.Wait():
+            print('FATAL: Failed to retrieve revisionExpr for %s' % proj)
+            sys.exit(1)
+        revisionExpr = gitcmd.stdout.split('\t')[0]
+        if not revisionExpr:
+            raise(ManifestParseError('Invalid SHA-1 revision project %s (%s)' %
+                                     (proj.remote.url, proj.revisionExpr)))
+        proj.revisionExpr = revisionExpr
+
 
 def _manifest_groups(manifest):
-  """Returns the manifest group string that should be synced
+    """Returns the manifest group string that should be synced
+
+    This is the same logic used by Command.GetProjects(), which is used during
+    repo sync
 
-  This is the same logic used by Command.GetProjects(), which is used during
-  repo sync
+    @param manifest: The XmlManifest object
+    """
+    mp = manifest.manifestProject
+    groups = mp.config.GetString('manifest.groups')
+    if not groups:
+        groups = 'default,platform-' + platform.system().lower()
+    return groups
 
-  @param manifest: The XmlManifest object
-  """
-  mp = manifest.manifestProject
-  groups = mp.config.GetString('manifest.groups')
-  if not groups:
-    groups = 'default,platform-' + platform.system().lower()
-  return groups
 
 def generate_gitc_manifest(gitc_manifest, manifest, paths=None):
-  """Generate a manifest for shafsd to use for this GITC client.
-
-  @param gitc_manifest: Current gitc manifest, or None if there isn't one yet.
-  @param manifest: A GitcManifest object loaded with the current repo manifest.
-  @param paths: List of project paths we want to update.
-  """
-
-  print('Generating GITC Manifest by fetching revision SHAs for each '
-        'project.')
-  if paths is None:
-    paths = manifest.paths.keys()
-
-  groups = [x for x in re.split(r'[,\s]+', _manifest_groups(manifest)) if x]
-
-  # Convert the paths to projects, and filter them to the matched groups.
-  projects = [manifest.paths[p] for p in paths]
-  projects = [p for p in projects if p.MatchesGroups(groups)]
-
-  if gitc_manifest is not None:
-    for path, proj in manifest.paths.iteritems():
-      if not proj.MatchesGroups(groups):
-        continue
-
-      if not proj.upstream and not git_config.IsId(proj.revisionExpr):
-        proj.upstream = proj.revisionExpr
-
-      if not path in gitc_manifest.paths:
-        # Any new projects need their first revision, even if we weren't asked
-        # for them.
-        projects.append(proj)
-      elif not path in paths:
-        # And copy revisions from the previous manifest if we're not updating
-        # them now.
-        gitc_proj = gitc_manifest.paths[path]
-        if gitc_proj.old_revision:
-          proj.revisionExpr = None
-          proj.old_revision = gitc_proj.old_revision
-        else:
-          proj.revisionExpr = gitc_proj.revisionExpr
-
-  index = 0
-  while index < len(projects):
-    _set_project_revisions(
-        projects[index:(index+NUM_BATCH_RETRIEVE_REVISIONID)])
-    index += NUM_BATCH_RETRIEVE_REVISIONID
-
-  if gitc_manifest is not None:
-    for path, proj in gitc_manifest.paths.iteritems():
-      if proj.old_revision and path in paths:
-        # If we updated a project that has been started, keep the old-revision
-        # updated.
-        repo_proj = manifest.paths[path]
-        repo_proj.old_revision = repo_proj.revisionExpr
-        repo_proj.revisionExpr = None
-
-  # Convert URLs from relative to absolute.
-  for _name, remote in manifest.remotes.iteritems():
-    remote.fetchUrl = remote.resolvedFetchUrl
-
-  # Save the manifest.
-  save_manifest(manifest)
+    """Generate a manifest for shafsd to use for this GITC client.
+
+    @param gitc_manifest: Current gitc manifest, or None if there isn't one yet.
+    @param manifest: A GitcManifest object loaded with the current repo manifest.
+    @param paths: List of project paths we want to update.
+    """
+
+    print('Generating GITC Manifest by fetching revision SHAs for each '
+          'project.')
+    if paths is None:
+        paths = manifest.paths.keys()
+
+    groups = [x for x in re.split(r'[,\s]+', _manifest_groups(manifest)) if x]
+
+    # Convert the paths to projects, and filter them to the matched groups.
+    projects = [manifest.paths[p] for p in paths]
+    projects = [p for p in projects if p.MatchesGroups(groups)]
+
+    if gitc_manifest is not None:
+        for path, proj in manifest.paths.iteritems():
+            if not proj.MatchesGroups(groups):
+                continue
+
+            if not proj.upstream and not git_config.IsId(proj.revisionExpr):
+                proj.upstream = proj.revisionExpr
+
+            if not path in gitc_manifest.paths:
+                # Any new projects need their first revision, even if we weren't asked
+                # for them.
+                projects.append(proj)
+            elif not path in paths:
+                # And copy revisions from the previous manifest if we're not updating
+                # them now.
+                gitc_proj = gitc_manifest.paths[path]
+                if gitc_proj.old_revision:
+                    proj.revisionExpr = None
+                    proj.old_revision = gitc_proj.old_revision
+                else:
+                    proj.revisionExpr = gitc_proj.revisionExpr
+
+    index = 0
+    while index < len(projects):
+        _set_project_revisions(
+            projects[index:(index+NUM_BATCH_RETRIEVE_REVISIONID)])
+        index += NUM_BATCH_RETRIEVE_REVISIONID
+
+    if gitc_manifest is not None:
+        for path, proj in gitc_manifest.paths.iteritems():
+            if proj.old_revision and path in paths:
+                # If we updated a project that has been started, keep the old-revision
+                # updated.
+                repo_proj = manifest.paths[path]
+                repo_proj.old_revision = repo_proj.revisionExpr
+                repo_proj.revisionExpr = None
+
+    # Convert URLs from relative to absolute.
+    for _name, remote in manifest.remotes.iteritems():
+        remote.fetchUrl = remote.resolvedFetchUrl
+
+    # Save the manifest.
+    save_manifest(manifest)
+
 
 def save_manifest(manifest, client_dir=None):
-  """Save the manifest file in the client_dir.
-
-  @param client_dir: Client directory to save the manifest in.
-  @param manifest: Manifest object to save.
-  """
-  if not client_dir:
-    client_dir = manifest.gitc_client_dir
-  with open(os.path.join(client_dir, '.manifest'), 'w') as f:
-    manifest.Save(f, groups=_manifest_groups(manifest))
-  # TODO(sbasi/jorg): Come up with a solution to remove the sleep below.
-  # Give the GITC filesystem time to register the manifest changes.
-  time.sleep(3)
+    """Save the manifest file in the client_dir.
+
+    @param client_dir: Client directory to save the manifest in.
+    @param manifest: Manifest object to save.
+    """
+    if not client_dir:
+        client_dir = manifest.gitc_client_dir
+    with open(os.path.join(client_dir, '.manifest'), 'w') as f:
+        manifest.Save(f, groups=_manifest_groups(manifest))
+    # TODO(sbasi/jorg): Come up with a solution to remove the sleep below.
+    # Give the GITC filesystem time to register the manifest changes.
+    time.sleep(3)
diff --git a/main.py b/main.py
index c5f1e9c..e59bee4 100755
--- a/main.py
+++ b/main.py
@@ -25,16 +25,16 @@ import time
 
 from pyversion import is_python3
 if is_python3():
-  import urllib.request
+    import urllib.request
 else:
-  import urllib2
-  urllib = imp.new_module('urllib')
-  urllib.request = urllib2
+    import urllib2
+    urllib = imp.new_module('urllib')
+    urllib.request = urllib2
 
 try:
-  import kerberos
+    import kerberos
 except ImportError:
-  kerberos = None
+    kerberos = None
 
 from color import SetDefaultColoring
 from trace import SetTrace
@@ -60,9 +60,9 @@ from wrapper import WrapperPath, Wrapper
 from subcmds import all_commands
 
 if not is_python3():
-  # pylint:disable=W0622
-  input = raw_input
-  # pylint:enable=W0622
+    # pylint:disable=W0622
+    input = raw_input
+    # pylint:enable=W0622
 
 global_options = optparse.OptionParser(
                  usage="repo [-p|--paginate|--no-pager] COMMAND [ARGS]"
@@ -86,446 +86,471 @@ global_options.add_option('--version',
                           dest='show_version', action='store_true',
                           help='display this version of repo')
 
-class _Repo(object):
-  def __init__(self, repodir):
-    self.repodir = repodir
-    self.commands = all_commands
-    # add 'branch' as an alias for 'branches'
-    all_commands['branch'] = all_commands['branches']
-
-  def _Run(self, argv):
-    result = 0
-    name = None
-    glob = []
-
-    for i in range(len(argv)):
-      if not argv[i].startswith('-'):
-        name = argv[i]
-        if i > 0:
-          glob = argv[:i]
-        argv = argv[i + 1:]
-        break
-    if not name:
-      glob = argv
-      name = 'help'
-      argv = []
-    gopts, _gargs = global_options.parse_args(glob)
-
-    if gopts.trace:
-      SetTrace()
-    if gopts.show_version:
-      if name == 'help':
-        name = 'version'
-      else:
-        print('fatal: invalid usage of --version', file=sys.stderr)
-        return 1
-
-    SetDefaultColoring(gopts.color)
 
-    try:
-      cmd = self.commands[name]
-    except KeyError:
-      print("repo: '%s' is not a repo command.  See 'repo help'." % name,
-            file=sys.stderr)
-      return 1
-
-    cmd.repodir = self.repodir
-    cmd.manifest = XmlManifest(cmd.repodir)
-    cmd.gitc_manifest = None
-    gitc_client_name = gitc_utils.parse_clientdir(os.getcwd())
-    if gitc_client_name:
-      cmd.gitc_manifest = GitcManifest(cmd.repodir, gitc_client_name)
-      cmd.manifest.isGitcClient = True
-
-    Editor.globalConfig = cmd.manifest.globalConfig
-
-    if not isinstance(cmd, MirrorSafeCommand) and cmd.manifest.IsMirror:
-      print("fatal: '%s' requires a working directory" % name,
-            file=sys.stderr)
-      return 1
-
-    if isinstance(cmd, GitcAvailableCommand) and not gitc_utils.get_gitc_manifest_dir():
-      print("fatal: '%s' requires GITC to be available" % name,
-            file=sys.stderr)
-      return 1
-
-    if isinstance(cmd, GitcClientCommand) and not gitc_client_name:
-      print("fatal: '%s' requires a GITC client" % name,
-            file=sys.stderr)
-      return 1
-
-    try:
-      copts, cargs = cmd.OptionParser.parse_args(argv)
-      copts = cmd.ReadEnvironmentOptions(copts)
-    except NoManifestException as e:
-      print('error: in `%s`: %s' % (' '.join([name] + argv), str(e)),
-        file=sys.stderr)
-      print('error: manifest missing or unreadable -- please run init',
-            file=sys.stderr)
-      return 1
-
-    if not gopts.no_pager and not isinstance(cmd, InteractiveCommand):
-      config = cmd.manifest.globalConfig
-      if gopts.pager:
-        use_pager = True
-      else:
-        use_pager = config.GetBoolean('pager.%s' % name)
-        if use_pager is None:
-          use_pager = cmd.WantPager(copts)
-      if use_pager:
-        RunPager(config)
-
-    start = time.time()
-    try:
-      result = cmd.Execute(copts, cargs)
-    except (DownloadError, ManifestInvalidRevisionError,
-        NoManifestException) as e:
-      print('error: in `%s`: %s' % (' '.join([name] + argv), str(e)),
-        file=sys.stderr)
-      if isinstance(e, NoManifestException):
-        print('error: manifest missing or unreadable -- please run init',
-              file=sys.stderr)
-      result = 1
-    except NoSuchProjectError as e:
-      if e.name:
-        print('error: project %s not found' % e.name, file=sys.stderr)
-      else:
-        print('error: no project in current directory', file=sys.stderr)
-      result = 1
-    except InvalidProjectGroupsError as e:
-      if e.name:
-        print('error: project group must be enabled for project %s' % e.name, file=sys.stderr)
-      else:
-        print('error: project group must be enabled for the project in the current directory', file=sys.stderr)
-      result = 1
-    finally:
-      elapsed = time.time() - start
-      hours, remainder = divmod(elapsed, 3600)
-      minutes, seconds = divmod(remainder, 60)
-      if gopts.time:
-        if hours == 0:
-          print('real\t%dm%.3fs' % (minutes, seconds), file=sys.stderr)
-        else:
-          print('real\t%dh%dm%.3fs' % (hours, minutes, seconds),
-                file=sys.stderr)
+class _Repo(object):
 
-    return result
+    def __init__(self, repodir):
+        self.repodir = repodir
+        self.commands = all_commands
+        # add 'branch' as an alias for 'branches'
+        all_commands['branch'] = all_commands['branches']
+
+    def _Run(self, argv):
+        result = 0
+        name = None
+        glob = []
+
+        for i in range(len(argv)):
+            if not argv[i].startswith('-'):
+                name = argv[i]
+                if i > 0:
+                    glob = argv[:i]
+                argv = argv[i + 1:]
+                break
+        if not name:
+            glob = argv
+            name = 'help'
+            argv = []
+        gopts, _gargs = global_options.parse_args(glob)
+
+        if gopts.trace:
+            SetTrace()
+        if gopts.show_version:
+            if name == 'help':
+                name = 'version'
+            else:
+                print('fatal: invalid usage of --version', file=sys.stderr)
+                return 1
+
+        SetDefaultColoring(gopts.color)
+
+        try:
+            cmd = self.commands[name]
+        except KeyError:
+            print("repo: '%s' is not a repo command.  See 'repo help'." % name,
+                  file=sys.stderr)
+            return 1
+
+        cmd.repodir = self.repodir
+        cmd.manifest = XmlManifest(cmd.repodir)
+        cmd.gitc_manifest = None
+        gitc_client_name = gitc_utils.parse_clientdir(os.getcwd())
+        if gitc_client_name:
+            cmd.gitc_manifest = GitcManifest(cmd.repodir, gitc_client_name)
+            cmd.manifest.isGitcClient = True
+
+        Editor.globalConfig = cmd.manifest.globalConfig
+
+        if not isinstance(cmd, MirrorSafeCommand) and cmd.manifest.IsMirror:
+            print("fatal: '%s' requires a working directory" % name,
+                  file=sys.stderr)
+            return 1
+
+        if isinstance(cmd, GitcAvailableCommand) and not gitc_utils.get_gitc_manifest_dir():
+            print("fatal: '%s' requires GITC to be available" % name,
+                  file=sys.stderr)
+            return 1
+
+        if isinstance(cmd, GitcClientCommand) and not gitc_client_name:
+            print("fatal: '%s' requires a GITC client" % name,
+                  file=sys.stderr)
+            return 1
+
+        try:
+            copts, cargs = cmd.OptionParser.parse_args(argv)
+            copts = cmd.ReadEnvironmentOptions(copts)
+        except NoManifestException as e:
+            print('error: in `%s`: %s' % (' '.join([name] + argv), str(e)),
+                  file=sys.stderr)
+            print('error: manifest missing or unreadable -- please run init',
+                  file=sys.stderr)
+            return 1
+
+        if not gopts.no_pager and not isinstance(cmd, InteractiveCommand):
+            config = cmd.manifest.globalConfig
+            if gopts.pager:
+                use_pager = True
+            else:
+                use_pager = config.GetBoolean('pager.%s' % name)
+                if use_pager is None:
+                    use_pager = cmd.WantPager(copts)
+            if use_pager:
+                RunPager(config)
+
+        start = time.time()
+        try:
+            result = cmd.Execute(copts, cargs)
+        except (DownloadError, ManifestInvalidRevisionError,
+                NoManifestException) as e:
+            print('error: in `%s`: %s' % (' '.join([name] + argv), str(e)),
+                  file=sys.stderr)
+            if isinstance(e, NoManifestException):
+                print('error: manifest missing or unreadable -- please run init',
+                      file=sys.stderr)
+            result = 1
+        except NoSuchProjectError as e:
+            if e.name:
+                print('error: project %s not found' % e.name, file=sys.stderr)
+            else:
+                print('error: no project in current directory', file=sys.stderr)
+            result = 1
+        except InvalidProjectGroupsError as e:
+            if e.name:
+                print('error: project group must be enabled for project %s' %
+                      e.name, file=sys.stderr)
+            else:
+                print(
+                    'error: project group must be enabled for the project in the current directory', file=sys.stderr)
+            result = 1
+        finally:
+            elapsed = time.time() - start
+            hours, remainder = divmod(elapsed, 3600)
+            minutes, seconds = divmod(remainder, 60)
+            if gopts.time:
+                if hours == 0:
+                    print('real\t%dm%.3fs' %
+                          (minutes, seconds), file=sys.stderr)
+                else:
+                    print('real\t%dh%dm%.3fs' % (hours, minutes, seconds),
+                          file=sys.stderr)
+
+        return result
 
 
 def _MyRepoPath():
-  return os.path.dirname(__file__)
+    return os.path.dirname(__file__)
 
 
 def _CheckWrapperVersion(ver, repo_path):
-  if not repo_path:
-    repo_path = '~/bin/repo'
+    if not repo_path:
+        repo_path = '~/bin/repo'
 
-  if not ver:
-    print('no --wrapper-version argument', file=sys.stderr)
-    sys.exit(1)
+    if not ver:
+        print('no --wrapper-version argument', file=sys.stderr)
+        sys.exit(1)
 
-  exp = Wrapper().VERSION
-  ver = tuple(map(int, ver.split('.')))
-  if len(ver) == 1:
-    ver = (0, ver[0])
+    exp = Wrapper().VERSION
+    ver = tuple(map(int, ver.split('.')))
+    if len(ver) == 1:
+        ver = (0, ver[0])
 
-  exp_str = '.'.join(map(str, exp))
-  if exp[0] > ver[0] or ver < (0, 4):
-    print("""
+    exp_str = '.'.join(map(str, exp))
+    if exp[0] > ver[0] or ver < (0, 4):
+        print("""
 !!! A new repo command (%5s) is available.    !!!
 !!! You must upgrade before you can continue:   !!!
 
     cp %s %s
 """ % (exp_str, WrapperPath(), repo_path), file=sys.stderr)
-    sys.exit(1)
+        sys.exit(1)
 
-  if exp > ver:
-    print("""
+    if exp > ver:
+        print("""
 ... A new repo command (%5s) is available.
 ... You should upgrade soon:
 
     cp %s %s
 """ % (exp_str, WrapperPath(), repo_path), file=sys.stderr)
 
+
 def _CheckRepoDir(repo_dir):
-  if not repo_dir:
-    print('no --repo-dir argument', file=sys.stderr)
-    sys.exit(1)
+    if not repo_dir:
+        print('no --repo-dir argument', file=sys.stderr)
+        sys.exit(1)
+
 
 def _PruneOptions(argv, opt):
-  i = 0
-  while i < len(argv):
-    a = argv[i]
-    if a == '--':
-      break
-    if a.startswith('--'):
-      eq = a.find('=')
-      if eq > 0:
-        a = a[0:eq]
-    if not opt.has_option(a):
-      del argv[i]
-      continue
-    i += 1
+    i = 0
+    while i < len(argv):
+        a = argv[i]
+        if a == '--':
+            break
+        if a.startswith('--'):
+            eq = a.find('=')
+            if eq > 0:
+                a = a[0:eq]
+        if not opt.has_option(a):
+            del argv[i]
+            continue
+        i += 1
 
 _user_agent = None
 
+
 def _UserAgent():
-  global _user_agent
-
-  if _user_agent is None:
-    py_version = sys.version_info
-
-    os_name = sys.platform
-    if os_name == 'linux2':
-      os_name = 'Linux'
-    elif os_name == 'win32':
-      os_name = 'Win32'
-    elif os_name == 'cygwin':
-      os_name = 'Cygwin'
-    elif os_name == 'darwin':
-      os_name = 'Darwin'
-
-    p = GitCommand(
-      None, ['describe', 'HEAD'],
-      cwd = _MyRepoPath(),
-      capture_stdout = True)
-    if p.Wait() == 0:
-      repo_version = p.stdout
-      if len(repo_version) > 0 and repo_version[-1] == '\n':
-        repo_version = repo_version[0:-1]
-      if len(repo_version) > 0 and repo_version[0] == 'v':
-        repo_version = repo_version[1:]
-    else:
-      repo_version = 'unknown'
-
-    _user_agent = 'git-repo/%s (%s) git/%s Python/%d.%d.%d' % (
-      repo_version,
-      os_name,
-      '.'.join(map(str, git.version_tuple())),
-      py_version[0], py_version[1], py_version[2])
-  return _user_agent
+    global _user_agent
+
+    if _user_agent is None:
+        py_version = sys.version_info
+
+        os_name = sys.platform
+        if os_name == 'linux2':
+            os_name = 'Linux'
+        elif os_name == 'win32':
+            os_name = 'Win32'
+        elif os_name == 'cygwin':
+            os_name = 'Cygwin'
+        elif os_name == 'darwin':
+            os_name = 'Darwin'
+
+        p = GitCommand(
+          None, ['describe', 'HEAD'],
+          cwd=_MyRepoPath(),
+          capture_stdout=True)
+        if p.Wait() == 0:
+            repo_version = p.stdout
+            if len(repo_version) > 0 and repo_version[-1] == '\n':
+                repo_version = repo_version[0:-1]
+            if len(repo_version) > 0 and repo_version[0] == 'v':
+                repo_version = repo_version[1:]
+        else:
+            repo_version = 'unknown'
+
+        _user_agent = 'git-repo/%s (%s) git/%s Python/%d.%d.%d' % (
+          repo_version,
+          os_name,
+          '.'.join(map(str, git.version_tuple())),
+          py_version[0], py_version[1], py_version[2])
+    return _user_agent
+
 
 class _UserAgentHandler(urllib.request.BaseHandler):
-  def http_request(self, req):
-    req.add_header('User-Agent', _UserAgent())
-    return req
 
-  def https_request(self, req):
-    req.add_header('User-Agent', _UserAgent())
-    return req
+    def http_request(self, req):
+        req.add_header('User-Agent', _UserAgent())
+        return req
+
+    def https_request(self, req):
+        req.add_header('User-Agent', _UserAgent())
+        return req
+
 
 def _AddPasswordFromUserInput(handler, msg, req):
-  # If repo could not find auth info from netrc, try to get it from user input
-  url = req.get_full_url()
-  user, password = handler.passwd.find_user_password(None, url)
-  if user is None:
-    print(msg)
-    try:
-      user = input('User: ')
-      password = getpass.getpass()
-    except KeyboardInterrupt:
-      return
-    handler.passwd.add_password(None, url, user, password)
+    # If repo could not find auth info from netrc, try to get it from user
+    # input
+    url = req.get_full_url()
+    user, password = handler.passwd.find_user_password(None, url)
+    if user is None:
+        print(msg)
+        try:
+            user = input('User: ')
+            password = getpass.getpass()
+        except KeyboardInterrupt:
+            return
+        handler.passwd.add_password(None, url, user, password)
+
 
 class _BasicAuthHandler(urllib.request.HTTPBasicAuthHandler):
-  def http_error_401(self, req, fp, code, msg, headers):
-    _AddPasswordFromUserInput(self, msg, req)
-    return urllib.request.HTTPBasicAuthHandler.http_error_401(
-      self, req, fp, code, msg, headers)
 
-  def http_error_auth_reqed(self, authreq, host, req, headers):
-    try:
-      old_add_header = req.add_header
-      def _add_header(name, val):
-        val = val.replace('\n', '')
-        old_add_header(name, val)
-      req.add_header = _add_header
-      return urllib.request.AbstractBasicAuthHandler.http_error_auth_reqed(
-        self, authreq, host, req, headers)
-    except:
-      reset = getattr(self, 'reset_retry_count', None)
-      if reset is not None:
-        reset()
-      elif getattr(self, 'retried', None):
-        self.retried = 0
-      raise
+    def http_error_401(self, req, fp, code, msg, headers):
+        _AddPasswordFromUserInput(self, msg, req)
+        return urllib.request.HTTPBasicAuthHandler.http_error_401(
+          self, req, fp, code, msg, headers)
+
+    def http_error_auth_reqed(self, authreq, host, req, headers):
+        try:
+            old_add_header = req.add_header
+
+            def _add_header(name, val):
+                val = val.replace('\n', '')
+                old_add_header(name, val)
+            req.add_header = _add_header
+            return urllib.request.AbstractBasicAuthHandler.http_error_auth_reqed(
+              self, authreq, host, req, headers)
+        except:
+            reset = getattr(self, 'reset_retry_count', None)
+            if reset is not None:
+                reset()
+            elif getattr(self, 'retried', None):
+                self.retried = 0
+            raise
+
 
 class _DigestAuthHandler(urllib.request.HTTPDigestAuthHandler):
-  def http_error_401(self, req, fp, code, msg, headers):
-    _AddPasswordFromUserInput(self, msg, req)
-    return urllib.request.HTTPDigestAuthHandler.http_error_401(
-      self, req, fp, code, msg, headers)
 
-  def http_error_auth_reqed(self, auth_header, host, req, headers):
-    try:
-      old_add_header = req.add_header
-      def _add_header(name, val):
-        val = val.replace('\n', '')
-        old_add_header(name, val)
-      req.add_header = _add_header
-      return urllib.request.AbstractDigestAuthHandler.http_error_auth_reqed(
-        self, auth_header, host, req, headers)
-    except:
-      reset = getattr(self, 'reset_retry_count', None)
-      if reset is not None:
-        reset()
-      elif getattr(self, 'retried', None):
-        self.retried = 0
-      raise
+    def http_error_401(self, req, fp, code, msg, headers):
+        _AddPasswordFromUserInput(self, msg, req)
+        return urllib.request.HTTPDigestAuthHandler.http_error_401(
+          self, req, fp, code, msg, headers)
+
+    def http_error_auth_reqed(self, auth_header, host, req, headers):
+        try:
+            old_add_header = req.add_header
+
+            def _add_header(name, val):
+                val = val.replace('\n', '')
+                old_add_header(name, val)
+            req.add_header = _add_header
+            return urllib.request.AbstractDigestAuthHandler.http_error_auth_reqed(
+              self, auth_header, host, req, headers)
+        except:
+            reset = getattr(self, 'reset_retry_count', None)
+            if reset is not None:
+                reset()
+            elif getattr(self, 'retried', None):
+                self.retried = 0
+            raise
+
 
 class _KerberosAuthHandler(urllib.request.BaseHandler):
-  def __init__(self):
-    self.retried = 0
-    self.context = None
-    self.handler_order = urllib.request.BaseHandler.handler_order - 50
 
-  def http_error_401(self, req, fp, code, msg, headers): # pylint:disable=unused-argument
-    host = req.get_host()
-    retry = self.http_error_auth_reqed('www-authenticate', host, req, headers)
-    return retry
+    def __init__(self):
+        self.retried = 0
+        self.context = None
+        self.handler_order = urllib.request.BaseHandler.handler_order - 50
+
+    def http_error_401(self, req, fp, code, msg, headers):  # pylint:disable=unused-argument
+        host = req.get_host()
+        retry = self.http_error_auth_reqed(
+            'www-authenticate', host, req, headers)
+        return retry
+
+    def http_error_auth_reqed(self, auth_header, host, req, headers):
+        try:
+            spn = "HTTP@%s" % host
+            authdata = self._negotiate_get_authdata(auth_header, headers)
+
+            if self.retried > 3:
+                raise urllib.request.HTTPError(req.get_full_url(), 401,
+                                               "Negotiate auth failed", headers, None)
+            else:
+                self.retried += 1
+
+            neghdr = self._negotiate_get_svctk(spn, authdata)
+            if neghdr is None:
+                return None
+
+            req.add_unredirected_header('Authorization', neghdr)
+            response = self.parent.open(req)
+
+            srvauth = self._negotiate_get_authdata(
+                auth_header, response.info())
+            if self._validate_response(srvauth):
+                return response
+        except kerberos.GSSError:
+            return None
+        except:
+            self.reset_retry_count()
+            raise
+        finally:
+            self._clean_context()
+
+    def reset_retry_count(self):
+        self.retried = 0
 
-  def http_error_auth_reqed(self, auth_header, host, req, headers):
-    try:
-      spn = "HTTP@%s" % host
-      authdata = self._negotiate_get_authdata(auth_header, headers)
+    def _negotiate_get_authdata(self, auth_header, headers):
+        authhdr = headers.get(auth_header, None)
+        if authhdr is not None:
+            for mech_tuple in authhdr.split(","):
+                mech, __, authdata = mech_tuple.strip().partition(" ")
+                if mech.lower() == "negotiate":
+                    return authdata.strip()
+        return None
+
+    def _negotiate_get_svctk(self, spn, authdata):
+        if authdata is None:
+            return None
+
+        result, self.context = kerberos.authGSSClientInit(spn)
+        if result < kerberos.AUTH_GSS_COMPLETE:
+            return None
 
-      if self.retried > 3:
-        raise urllib.request.HTTPError(req.get_full_url(), 401,
-          "Negotiate auth failed", headers, None)
-      else:
-        self.retried += 1
+        result = kerberos.authGSSClientStep(self.context, authdata)
+        if result < kerberos.AUTH_GSS_CONTINUE:
+            return None
 
-      neghdr = self._negotiate_get_svctk(spn, authdata)
-      if neghdr is None:
+        response = kerberos.authGSSClientResponse(self.context)
+        return "Negotiate %s" % response
+
+    def _validate_response(self, authdata):
+        if authdata is None:
+            return None
+        result = kerberos.authGSSClientStep(self.context, authdata)
+        if result == kerberos.AUTH_GSS_COMPLETE:
+            return True
         return None
 
-      req.add_unredirected_header('Authorization', neghdr)
-      response = self.parent.open(req)
-
-      srvauth = self._negotiate_get_authdata(auth_header, response.info())
-      if self._validate_response(srvauth):
-        return response
-    except kerberos.GSSError:
-      return None
-    except:
-      self.reset_retry_count()
-      raise
-    finally:
-      self._clean_context()
-
-  def reset_retry_count(self):
-    self.retried = 0
-
-  def _negotiate_get_authdata(self, auth_header, headers):
-    authhdr = headers.get(auth_header, None)
-    if authhdr is not None:
-      for mech_tuple in authhdr.split(","):
-        mech, __, authdata = mech_tuple.strip().partition(" ")
-        if mech.lower() == "negotiate":
-          return authdata.strip()
-    return None
-
-  def _negotiate_get_svctk(self, spn, authdata):
-    if authdata is None:
-      return None
-
-    result, self.context = kerberos.authGSSClientInit(spn)
-    if result < kerberos.AUTH_GSS_COMPLETE:
-      return None
-
-    result = kerberos.authGSSClientStep(self.context, authdata)
-    if result < kerberos.AUTH_GSS_CONTINUE:
-      return None
-
-    response = kerberos.authGSSClientResponse(self.context)
-    return "Negotiate %s" % response
-
-  def _validate_response(self, authdata):
-    if authdata is None:
-      return None
-    result = kerberos.authGSSClientStep(self.context, authdata)
-    if result == kerberos.AUTH_GSS_COMPLETE:
-      return True
-    return None
-
-  def _clean_context(self):
-    if self.context is not None:
-      kerberos.authGSSClientClean(self.context)
-      self.context = None
+    def _clean_context(self):
+        if self.context is not None:
+            kerberos.authGSSClientClean(self.context)
+            self.context = None
+
 
 def init_http():
-  handlers = [_UserAgentHandler()]
-
-  mgr = urllib.request.HTTPPasswordMgrWithDefaultRealm()
-  try:
-    n = netrc.netrc()
-    for host in n.hosts:
-      p = n.hosts[host]
-      mgr.add_password(p[1], 'http://%s/'  % host, p[0], p[2])
-      mgr.add_password(p[1], 'https://%s/' % host, p[0], p[2])
-  except netrc.NetrcParseError:
-    pass
-  except IOError:
-    pass
-  handlers.append(_BasicAuthHandler(mgr))
-  handlers.append(_DigestAuthHandler(mgr))
-  if kerberos:
-    handlers.append(_KerberosAuthHandler())
-
-  if 'http_proxy' in os.environ:
-    url = os.environ['http_proxy']
-    handlers.append(urllib.request.ProxyHandler({'http': url, 'https': url}))
-  if 'REPO_CURL_VERBOSE' in os.environ:
-    handlers.append(urllib.request.HTTPHandler(debuglevel=1))
-    handlers.append(urllib.request.HTTPSHandler(debuglevel=1))
-  urllib.request.install_opener(urllib.request.build_opener(*handlers))
+    handlers = [_UserAgentHandler()]
 
-def _Main(argv):
-  result = 0
-
-  opt = optparse.OptionParser(usage="repo wrapperinfo -- ...")
-  opt.add_option("--repo-dir", dest="repodir",
-                 help="path to .repo/")
-  opt.add_option("--wrapper-version", dest="wrapper_version",
-                 help="version of the wrapper script")
-  opt.add_option("--wrapper-path", dest="wrapper_path",
-                 help="location of the wrapper script")
-  _PruneOptions(argv, opt)
-  opt, argv = opt.parse_args(argv)
-
-  _CheckWrapperVersion(opt.wrapper_version, opt.wrapper_path)
-  _CheckRepoDir(opt.repodir)
-
-  Version.wrapper_version = opt.wrapper_version
-  Version.wrapper_path = opt.wrapper_path
-
-  repo = _Repo(opt.repodir)
-  try:
-    try:
-      init_ssh()
-      init_http()
-      result = repo._Run(argv) or 0
-    finally:
-      close_ssh()
-  except KeyboardInterrupt:
-    print('aborted by user', file=sys.stderr)
-    result = 1
-  except ManifestParseError as mpe:
-    print('fatal: %s' % mpe, file=sys.stderr)
-    result = 1
-  except RepoChangedException as rce:
-    # If repo changed, re-exec ourselves.
-    #
-    argv = list(sys.argv)
-    argv.extend(rce.extra_args)
+    mgr = urllib.request.HTTPPasswordMgrWithDefaultRealm()
     try:
-      os.execv(__file__, argv)
-    except OSError as e:
-      print('fatal: cannot restart repo after upgrade', file=sys.stderr)
-      print('fatal: %s' % e, file=sys.stderr)
-      result = 128
+        n = netrc.netrc()
+        for host in n.hosts:
+            p = n.hosts[host]
+            mgr.add_password(p[1], 'http://%s/' % host, p[0], p[2])
+            mgr.add_password(p[1], 'https://%s/' % host, p[0], p[2])
+    except netrc.NetrcParseError:
+        pass
+    except IOError:
+        pass
+    handlers.append(_BasicAuthHandler(mgr))
+    handlers.append(_DigestAuthHandler(mgr))
+    if kerberos:
+        handlers.append(_KerberosAuthHandler())
+
+    if 'http_proxy' in os.environ:
+        url = os.environ['http_proxy']
+        handlers.append(urllib.request.ProxyHandler(
+            {'http': url, 'https': url}))
+    if 'REPO_CURL_VERBOSE' in os.environ:
+        handlers.append(urllib.request.HTTPHandler(debuglevel=1))
+        handlers.append(urllib.request.HTTPSHandler(debuglevel=1))
+    urllib.request.install_opener(urllib.request.build_opener(*handlers))
+
+
+def _Main(argv):
+    result = 0
 
-  sys.exit(result)
+    opt = optparse.OptionParser(usage="repo wrapperinfo -- ...")
+    opt.add_option("--repo-dir", dest="repodir",
+                   help="path to .repo/")
+    opt.add_option("--wrapper-version", dest="wrapper_version",
+                   help="version of the wrapper script")
+    opt.add_option("--wrapper-path", dest="wrapper_path",
+                   help="location of the wrapper script")
+    _PruneOptions(argv, opt)
+    opt, argv = opt.parse_args(argv)
+
+    _CheckWrapperVersion(opt.wrapper_version, opt.wrapper_path)
+    _CheckRepoDir(opt.repodir)
+
+    Version.wrapper_version = opt.wrapper_version
+    Version.wrapper_path = opt.wrapper_path
+
+    repo = _Repo(opt.repodir)
+    try:
+        try:
+            init_ssh()
+            init_http()
+            result = repo._Run(argv) or 0
+        finally:
+            close_ssh()
+    except KeyboardInterrupt:
+        print('aborted by user', file=sys.stderr)
+        result = 1
+    except ManifestParseError as mpe:
+        print('fatal: %s' % mpe, file=sys.stderr)
+        result = 1
+    except RepoChangedException as rce:
+        # If repo changed, re-exec ourselves.
+        #
+        argv = list(sys.argv)
+        argv.extend(rce.extra_args)
+        try:
+            os.execv(__file__, argv)
+        except OSError as e:
+            print('fatal: cannot restart repo after upgrade', file=sys.stderr)
+            print('fatal: %s' % e, file=sys.stderr)
+            result = 128
+
+    sys.exit(result)
 
 if __name__ == '__main__':
-  _Main(sys.argv[1:])
+    _Main(sys.argv[1:])
diff --git a/manifest_xml.py b/manifest_xml.py
index 0859e1f..0efa153 100644
--- a/manifest_xml.py
+++ b/manifest_xml.py
@@ -22,12 +22,12 @@ import xml.dom.minidom
 
 from pyversion import is_python3
 if is_python3():
-  import urllib.parse
+    import urllib.parse
 else:
-  import imp
-  import urlparse
-  urllib = imp.new_module('urllib')
-  urllib.parse = urlparse
+    import imp
+    import urlparse
+    urllib = imp.new_module('urllib')
+    urllib.parse = urlparse
 
 import gitc_utils
 from git_config import GitConfig
@@ -53,942 +53,963 @@ urllib.parse.uses_netloc.extend([
     'sso',
     'rpc'])
 
+
 class _Default(object):
-  """Project defaults within the manifest."""
+    """Project defaults within the manifest."""
+
+    revisionExpr = None
+    destBranchExpr = None
+    remote = None
+    sync_j = 1
+    sync_c = False
+    sync_s = False
 
-  revisionExpr = None
-  destBranchExpr = None
-  remote = None
-  sync_j = 1
-  sync_c = False
-  sync_s = False
+    def __eq__(self, other):
+        return self.__dict__ == other.__dict__
 
-  def __eq__(self, other):
-    return self.__dict__ == other.__dict__
+    def __ne__(self, other):
+        return self.__dict__ != other.__dict__
 
-  def __ne__(self, other):
-    return self.__dict__ != other.__dict__
 
 class _XmlRemote(object):
-  def __init__(self,
-               name,
-               alias=None,
-               fetch=None,
-               pushUrl=None,
-               manifestUrl=None,
-               review=None,
-               revision=None):
-    self.name = name
-    self.fetchUrl = fetch
-    self.pushUrl = pushUrl
-    self.manifestUrl = manifestUrl
-    self.remoteAlias = alias
-    self.reviewUrl = review
-    self.revision = revision
-    self.resolvedFetchUrl = self._resolveFetchUrl()
-
-  def __eq__(self, other):
-    return self.__dict__ == other.__dict__
-
-  def __ne__(self, other):
-    return self.__dict__ != other.__dict__
-
-  def _resolveFetchUrl(self):
-    url = self.fetchUrl.rstrip('/')
-    manifestUrl = self.manifestUrl.rstrip('/')
-    # urljoin will gets confused over quite a few things.  The ones we care
-    # about here are:
-    # * no scheme in the base url, like <hostname:port>
-    # We handle no scheme by replacing it with an obscure protocol, gopher
-    # and then replacing it with the original when we are done.
-
-    if manifestUrl.find(':') != manifestUrl.find('/') - 1:
-      url = urllib.parse.urljoin('gopher://' + manifestUrl, url)
-      url = re.sub(r'^gopher://', '', url)
-    else:
-      url = urllib.parse.urljoin(manifestUrl, url)
-    return url
-
-  def ToRemoteSpec(self, projectName):
-    url = self.resolvedFetchUrl.rstrip('/') + '/' + projectName
-    remoteName = self.name
-    if self.remoteAlias:
-      remoteName = self.remoteAlias
-    return RemoteSpec(remoteName,
-                      url=url,
-                      pushUrl=self.pushUrl,
-                      review=self.reviewUrl,
-                      orig_name=self.name)
 
-class XmlManifest(object):
-  """manages the repo configuration file"""
-
-  def __init__(self, repodir):
-    self.repodir = os.path.abspath(repodir)
-    self.topdir = os.path.dirname(self.repodir)
-    self.manifestFile = os.path.join(self.repodir, MANIFEST_FILE_NAME)
-    self.globalConfig = GitConfig.ForUser()
-    self.localManifestWarning = False
-    self.isGitcClient = False
-
-    self.repoProject = MetaProject(self, 'repo',
-      gitdir   = os.path.join(repodir, 'repo/.git'),
-      worktree = os.path.join(repodir, 'repo'))
-
-    self.manifestProject = MetaProject(self, 'manifests',
-      gitdir   = os.path.join(repodir, 'manifests.git'),
-      worktree = os.path.join(repodir, 'manifests'))
-
-    self._Unload()
-
-  def Override(self, name):
-    """Use a different manifest, just for the current instantiation.
-    """
-    path = os.path.join(self.manifestProject.worktree, name)
-    if not os.path.isfile(path):
-      raise ManifestParseError('manifest %s not found' % name)
-
-    old = self.manifestFile
-    try:
-      self.manifestFile = path
-      self._Unload()
-      self._Load()
-    finally:
-      self.manifestFile = old
-
-  def Link(self, name):
-    """Update the repo metadata to use a different manifest.
-    """
-    self.Override(name)
-
-    try:
-      if os.path.lexists(self.manifestFile):
-        os.remove(self.manifestFile)
-      os.symlink('manifests/%s' % name, self.manifestFile)
-    except OSError as e:
-      raise ManifestParseError('cannot link manifest %s: %s' % (name, str(e)))
-
-  def _RemoteToXml(self, r, doc, root):
-    e = doc.createElement('remote')
-    root.appendChild(e)
-    e.setAttribute('name', r.name)
-    e.setAttribute('fetch', r.fetchUrl)
-    if r.pushUrl is not None:
-      e.setAttribute('pushurl', r.pushUrl)
-    if r.remoteAlias is not None:
-      e.setAttribute('alias', r.remoteAlias)
-    if r.reviewUrl is not None:
-      e.setAttribute('review', r.reviewUrl)
-    if r.revision is not None:
-      e.setAttribute('revision', r.revision)
-
-  def _ParseGroups(self, groups):
-    return [x for x in re.split(r'[,\s]+', groups) if x]
-
-  def Save(self, fd, peg_rev=False, peg_rev_upstream=True, groups=None):
-    """Write the current manifest out to the given file descriptor.
-    """
-    mp = self.manifestProject
-
-    if groups is None:
-      groups = mp.config.GetString('manifest.groups')
-    if groups:
-      groups = self._ParseGroups(groups)
-
-    doc = xml.dom.minidom.Document()
-    root = doc.createElement('manifest')
-    doc.appendChild(root)
-
-    # Save out the notice.  There's a little bit of work here to give it the
-    # right whitespace, which assumes that the notice is automatically indented
-    # by 4 by minidom.
-    if self.notice:
-      notice_element = root.appendChild(doc.createElement('notice'))
-      notice_lines = self.notice.splitlines()
-      indented_notice = ('\n'.join(" "*4 + line for line in notice_lines))[4:]
-      notice_element.appendChild(doc.createTextNode(indented_notice))
-
-    d = self.default
-
-    for r in sorted(self.remotes):
-      self._RemoteToXml(self.remotes[r], doc, root)
-    if self.remotes:
-      root.appendChild(doc.createTextNode(''))
-
-    have_default = False
-    e = doc.createElement('default')
-    if d.remote:
-      have_default = True
-      e.setAttribute('remote', d.remote.name)
-    if d.revisionExpr:
-      have_default = True
-      e.setAttribute('revision', d.revisionExpr)
-    if d.destBranchExpr:
-      have_default = True
-      e.setAttribute('dest-branch', d.destBranchExpr)
-    if d.sync_j > 1:
-      have_default = True
-      e.setAttribute('sync-j', '%d' % d.sync_j)
-    if d.sync_c:
-      have_default = True
-      e.setAttribute('sync-c', 'true')
-    if d.sync_s:
-      have_default = True
-      e.setAttribute('sync-s', 'true')
-    if have_default:
-      root.appendChild(e)
-      root.appendChild(doc.createTextNode(''))
-
-    if self._manifest_server:
-      e = doc.createElement('manifest-server')
-      e.setAttribute('url', self._manifest_server)
-      root.appendChild(e)
-      root.appendChild(doc.createTextNode(''))
-
-    def output_projects(parent, parent_node, projects):
-      for project_name in projects:
-        for project in self._projects[project_name]:
-          output_project(parent, parent_node, project)
-
-    def output_project(parent, parent_node, p):
-      if not p.MatchesGroups(groups):
-        return
-
-      name = p.name
-      relpath = p.relpath
-      if parent:
-        name = self._UnjoinName(parent.name, name)
-        relpath = self._UnjoinRelpath(parent.relpath, relpath)
-
-      e = doc.createElement('project')
-      parent_node.appendChild(e)
-      e.setAttribute('name', name)
-      if relpath != name:
-        e.setAttribute('path', relpath)
-      remoteName = None
-      if d.remote:
-        remoteName = d.remote.name
-      if not d.remote or p.remote.orig_name != remoteName:
-        remoteName = p.remote.orig_name
-        e.setAttribute('remote', remoteName)
-      if peg_rev:
-        if self.IsMirror:
-          value = p.bare_git.rev_parse(p.revisionExpr + '^0')
+    def __init__(self,
+                 name,
+                 alias=None,
+                 fetch=None,
+                 pushUrl=None,
+                 manifestUrl=None,
+                 review=None,
+                 revision=None):
+        self.name = name
+        self.fetchUrl = fetch
+        self.pushUrl = pushUrl
+        self.manifestUrl = manifestUrl
+        self.remoteAlias = alias
+        self.reviewUrl = review
+        self.revision = revision
+        self.resolvedFetchUrl = self._resolveFetchUrl()
+
+    def __eq__(self, other):
+        return self.__dict__ == other.__dict__
+
+    def __ne__(self, other):
+        return self.__dict__ != other.__dict__
+
+    def _resolveFetchUrl(self):
+        url = self.fetchUrl.rstrip('/')
+        manifestUrl = self.manifestUrl.rstrip('/')
+        # urljoin will gets confused over quite a few things.  The ones we care
+        # about here are:
+        # * no scheme in the base url, like <hostname:port>
+        # We handle no scheme by replacing it with an obscure protocol, gopher
+        # and then replacing it with the original when we are done.
+
+        if manifestUrl.find(':') != manifestUrl.find('/') - 1:
+            url = urllib.parse.urljoin('gopher://' + manifestUrl, url)
+            url = re.sub(r'^gopher://', '', url)
         else:
-          value = p.work_git.rev_parse(HEAD + '^0')
-        e.setAttribute('revision', value)
-        if peg_rev_upstream:
-          if p.upstream:
-            e.setAttribute('upstream', p.upstream)
-          elif value != p.revisionExpr:
-            # Only save the origin if the origin is not a sha1, and the default
-            # isn't our value
-            e.setAttribute('upstream', p.revisionExpr)
-      else:
-        revision = self.remotes[p.remote.orig_name].revision or d.revisionExpr
-        if not revision or revision != p.revisionExpr:
-          e.setAttribute('revision', p.revisionExpr)
-        if p.upstream and p.upstream != p.revisionExpr:
-          e.setAttribute('upstream', p.upstream)
-
-      if p.dest_branch and p.dest_branch != d.destBranchExpr:
-        e.setAttribute('dest-branch', p.dest_branch)
-
-      for c in p.copyfiles:
-        ce = doc.createElement('copyfile')
-        ce.setAttribute('src', c.src)
-        ce.setAttribute('dest', c.dest)
-        e.appendChild(ce)
-
-      for l in p.linkfiles:
-        le = doc.createElement('linkfile')
-        le.setAttribute('src', l.src)
-        le.setAttribute('dest', l.dest)
-        e.appendChild(le)
-
-      default_groups = ['all', 'name:%s' % p.name, 'path:%s' % p.relpath]
-      egroups = [g for g in p.groups if g not in default_groups]
-      if egroups:
-        e.setAttribute('groups', ','.join(egroups))
-
-      for a in p.annotations:
-        if a.keep == "true":
-          ae = doc.createElement('annotation')
-          ae.setAttribute('name', a.name)
-          ae.setAttribute('value', a.value)
-          e.appendChild(ae)
-
-      if p.sync_c:
-        e.setAttribute('sync-c', 'true')
-
-      if p.sync_s:
-        e.setAttribute('sync-s', 'true')
-
-      if p.clone_depth:
-        e.setAttribute('clone-depth', str(p.clone_depth))
-
-      self._output_manifest_project_extras(p, e)
-
-      if p.subprojects:
-        subprojects = set(subp.name for subp in p.subprojects)
-        output_projects(p, e, list(sorted(subprojects)))
-
-    projects = set(p.name for p in self._paths.values() if not p.parent)
-    output_projects(None, root, list(sorted(projects)))
-
-    if self._repo_hooks_project:
-      root.appendChild(doc.createTextNode(''))
-      e = doc.createElement('repo-hooks')
-      e.setAttribute('in-project', self._repo_hooks_project.name)
-      e.setAttribute('enabled-list',
-                     ' '.join(self._repo_hooks_project.enabled_repo_hooks))
-      root.appendChild(e)
-
-    doc.writexml(fd, '', '  ', '\n', 'UTF-8')
-
-  def _output_manifest_project_extras(self, p, e):
-    """Manifests can modify e if they support extra project attributes."""
-    pass
-
-  @property
-  def paths(self):
-    self._Load()
-    return self._paths
-
-  @property
-  def projects(self):
-    self._Load()
-    return list(self._paths.values())
-
-  @property
-  def remotes(self):
-    self._Load()
-    return self._remotes
-
-  @property
-  def default(self):
-    self._Load()
-    return self._default
-
-  @property
-  def repo_hooks_project(self):
-    self._Load()
-    return self._repo_hooks_project
-
-  @property
-  def notice(self):
-    self._Load()
-    return self._notice
-
-  @property
-  def manifest_server(self):
-    self._Load()
-    return self._manifest_server
-
-  @property
-  def IsMirror(self):
-    return self.manifestProject.config.GetBoolean('repo.mirror')
-
-  @property
-  def IsArchive(self):
-    return self.manifestProject.config.GetBoolean('repo.archive')
-
-  def _Unload(self):
-    self._loaded = False
-    self._projects = {}
-    self._paths = {}
-    self._remotes = {}
-    self._default = None
-    self._repo_hooks_project = None
-    self._notice = None
-    self.branch = None
-    self._manifest_server = None
-
-  def _Load(self):
-    if not self._loaded:
-      m = self.manifestProject
-      b = m.GetBranch(m.CurrentBranch).merge
-      if b is not None and b.startswith(R_HEADS):
-        b = b[len(R_HEADS):]
-      self.branch = b
-
-      nodes = []
-      nodes.append(self._ParseManifestXml(self.manifestFile,
-                                          self.manifestProject.worktree))
-
-      local = os.path.join(self.repodir, LOCAL_MANIFEST_NAME)
-      if os.path.exists(local):
-        if not self.localManifestWarning:
-          self.localManifestWarning = True
-          print('warning: %s is deprecated; put local manifests in `%s` instead'
-                % (LOCAL_MANIFEST_NAME, os.path.join(self.repodir, LOCAL_MANIFESTS_DIR_NAME)),
-                file=sys.stderr)
-        nodes.append(self._ParseManifestXml(local, self.repodir))
-
-      local_dir = os.path.abspath(os.path.join(self.repodir, LOCAL_MANIFESTS_DIR_NAME))
-      try:
-        for local_file in sorted(os.listdir(local_dir)):
-          if local_file.endswith('.xml'):
-            local = os.path.join(local_dir, local_file)
-            nodes.append(self._ParseManifestXml(local, self.repodir))
-      except OSError:
-        pass
+            url = urllib.parse.urljoin(manifestUrl, url)
+        return url
 
-      try:
-        self._ParseManifest(nodes)
-      except ManifestParseError as e:
-        # There was a problem parsing, unload ourselves in case they catch
-        # this error and try again later, we will show the correct error
-        self._Unload()
-        raise e
+    def ToRemoteSpec(self, projectName):
+        url = self.resolvedFetchUrl.rstrip('/') + '/' + projectName
+        remoteName = self.name
+        if self.remoteAlias:
+            remoteName = self.remoteAlias
+        return RemoteSpec(remoteName,
+                          url=url,
+                          pushUrl=self.pushUrl,
+                          review=self.reviewUrl,
+                          orig_name=self.name)
 
-      if self.IsMirror:
-        self._AddMetaProjectMirror(self.repoProject)
-        self._AddMetaProjectMirror(self.manifestProject)
 
-      self._loaded = True
+class XmlManifest(object):
+    """manages the repo configuration file"""
+
+    def __init__(self, repodir):
+        self.repodir = os.path.abspath(repodir)
+        self.topdir = os.path.dirname(self.repodir)
+        self.manifestFile = os.path.join(self.repodir, MANIFEST_FILE_NAME)
+        self.globalConfig = GitConfig.ForUser()
+        self.localManifestWarning = False
+        self.isGitcClient = False
+
+        self.repoProject = MetaProject(self, 'repo',
+                                       gitdir=os.path.join(
+                                           repodir, 'repo/.git'),
+                                       worktree=os.path.join(repodir, 'repo'))
+
+        self.manifestProject = MetaProject(self, 'manifests',
+                                           gitdir=os.path.join(
+                                               repodir, 'manifests.git'),
+                                           worktree=os.path.join(repodir, 'manifests'))
+
+        self._Unload()
 
-  def _ParseManifestXml(self, path, include_root):
-    try:
-      root = xml.dom.minidom.parse(path)
-    except (OSError, xml.parsers.expat.ExpatError) as e:
-      raise ManifestParseError("error parsing manifest %s: %s" % (path, e))
+    def Override(self, name):
+        """Use a different manifest, just for the current instantiation.
+        """
+        path = os.path.join(self.manifestProject.worktree, name)
+        if not os.path.isfile(path):
+            raise ManifestParseError('manifest %s not found' % name)
 
-    if not root or not root.childNodes:
-      raise ManifestParseError("no root node in %s" % (path,))
+        old = self.manifestFile
+        try:
+            self.manifestFile = path
+            self._Unload()
+            self._Load()
+        finally:
+            self.manifestFile = old
 
-    for manifest in root.childNodes:
-      if manifest.nodeName == 'manifest':
-        break
-    else:
-      raise ManifestParseError("no <manifest> in %s" % (path,))
+    def Link(self, name):
+        """Update the repo metadata to use a different manifest.
+        """
+        self.Override(name)
 
-    nodes = []
-    for node in manifest.childNodes:  # pylint:disable=W0631
-                                      # We only get here if manifest is initialised
-      if node.nodeName == 'include':
-        name = self._reqatt(node, 'name')
-        fp = os.path.join(include_root, name)
-        if not os.path.isfile(fp):
-          raise ManifestParseError("include %s doesn't exist or isn't a file"
-              % (name,))
         try:
-          nodes.extend(self._ParseManifestXml(fp, include_root))
-        # should isolate this to the exact exception, but that's
-        # tricky.  actual parsing implementation may vary.
-        except (KeyboardInterrupt, RuntimeError, SystemExit):
-          raise
-        except Exception as e:
-          raise ManifestParseError(
-              "failed parsing included manifest %s: %s", (name, e))
-      else:
-        nodes.append(node)
-    return nodes
-
-  def _ParseManifest(self, node_list):
-    for node in itertools.chain(*node_list):
-      if node.nodeName == 'remote':
-        remote = self._ParseRemote(node)
-        if remote:
-          if remote.name in self._remotes:
-            if remote != self._remotes[remote.name]:
-              raise ManifestParseError(
-                  'remote %s already exists with different attributes' %
-                  (remote.name))
-          else:
-            self._remotes[remote.name] = remote
-
-    for node in itertools.chain(*node_list):
-      if node.nodeName == 'default':
-        new_default = self._ParseDefault(node)
+            if os.path.lexists(self.manifestFile):
+                os.remove(self.manifestFile)
+            os.symlink('manifests/%s' % name, self.manifestFile)
+        except OSError as e:
+            raise ManifestParseError(
+                'cannot link manifest %s: %s' % (name, str(e)))
+
+    def _RemoteToXml(self, r, doc, root):
+        e = doc.createElement('remote')
+        root.appendChild(e)
+        e.setAttribute('name', r.name)
+        e.setAttribute('fetch', r.fetchUrl)
+        if r.pushUrl is not None:
+            e.setAttribute('pushurl', r.pushUrl)
+        if r.remoteAlias is not None:
+            e.setAttribute('alias', r.remoteAlias)
+        if r.reviewUrl is not None:
+            e.setAttribute('review', r.reviewUrl)
+        if r.revision is not None:
+            e.setAttribute('revision', r.revision)
+
+    def _ParseGroups(self, groups):
+        return [x for x in re.split(r'[,\s]+', groups) if x]
+
+    def Save(self, fd, peg_rev=False, peg_rev_upstream=True, groups=None):
+        """Write the current manifest out to the given file descriptor.
+        """
+        mp = self.manifestProject
+
+        if groups is None:
+            groups = mp.config.GetString('manifest.groups')
+        if groups:
+            groups = self._ParseGroups(groups)
+
+        doc = xml.dom.minidom.Document()
+        root = doc.createElement('manifest')
+        doc.appendChild(root)
+
+        # Save out the notice.  There's a little bit of work here to give it the
+        # right whitespace, which assumes that the notice is automatically indented
+        # by 4 by minidom.
+        if self.notice:
+            notice_element = root.appendChild(doc.createElement('notice'))
+            notice_lines = self.notice.splitlines()
+            indented_notice = (
+                '\n'.join(" "*4 + line for line in notice_lines))[4:]
+            notice_element.appendChild(doc.createTextNode(indented_notice))
+
+        d = self.default
+
+        for r in sorted(self.remotes):
+            self._RemoteToXml(self.remotes[r], doc, root)
+        if self.remotes:
+            root.appendChild(doc.createTextNode(''))
+
+        have_default = False
+        e = doc.createElement('default')
+        if d.remote:
+            have_default = True
+            e.setAttribute('remote', d.remote.name)
+        if d.revisionExpr:
+            have_default = True
+            e.setAttribute('revision', d.revisionExpr)
+        if d.destBranchExpr:
+            have_default = True
+            e.setAttribute('dest-branch', d.destBranchExpr)
+        if d.sync_j > 1:
+            have_default = True
+            e.setAttribute('sync-j', '%d' % d.sync_j)
+        if d.sync_c:
+            have_default = True
+            e.setAttribute('sync-c', 'true')
+        if d.sync_s:
+            have_default = True
+            e.setAttribute('sync-s', 'true')
+        if have_default:
+            root.appendChild(e)
+            root.appendChild(doc.createTextNode(''))
+
+        if self._manifest_server:
+            e = doc.createElement('manifest-server')
+            e.setAttribute('url', self._manifest_server)
+            root.appendChild(e)
+            root.appendChild(doc.createTextNode(''))
+
+        def output_projects(parent, parent_node, projects):
+            for project_name in projects:
+                for project in self._projects[project_name]:
+                    output_project(parent, parent_node, project)
+
+        def output_project(parent, parent_node, p):
+            if not p.MatchesGroups(groups):
+                return
+
+            name = p.name
+            relpath = p.relpath
+            if parent:
+                name = self._UnjoinName(parent.name, name)
+                relpath = self._UnjoinRelpath(parent.relpath, relpath)
+
+            e = doc.createElement('project')
+            parent_node.appendChild(e)
+            e.setAttribute('name', name)
+            if relpath != name:
+                e.setAttribute('path', relpath)
+            remoteName = None
+            if d.remote:
+                remoteName = d.remote.name
+            if not d.remote or p.remote.orig_name != remoteName:
+                remoteName = p.remote.orig_name
+                e.setAttribute('remote', remoteName)
+            if peg_rev:
+                if self.IsMirror:
+                    value = p.bare_git.rev_parse(p.revisionExpr + '^0')
+                else:
+                    value = p.work_git.rev_parse(HEAD + '^0')
+                e.setAttribute('revision', value)
+                if peg_rev_upstream:
+                    if p.upstream:
+                        e.setAttribute('upstream', p.upstream)
+                    elif value != p.revisionExpr:
+                        # Only save the origin if the origin is not a sha1, and the default
+                        # isn't our value
+                        e.setAttribute('upstream', p.revisionExpr)
+            else:
+                revision = self.remotes[
+                    p.remote.orig_name].revision or d.revisionExpr
+                if not revision or revision != p.revisionExpr:
+                    e.setAttribute('revision', p.revisionExpr)
+                if p.upstream and p.upstream != p.revisionExpr:
+                    e.setAttribute('upstream', p.upstream)
+
+            if p.dest_branch and p.dest_branch != d.destBranchExpr:
+                e.setAttribute('dest-branch', p.dest_branch)
+
+            for c in p.copyfiles:
+                ce = doc.createElement('copyfile')
+                ce.setAttribute('src', c.src)
+                ce.setAttribute('dest', c.dest)
+                e.appendChild(ce)
+
+            for l in p.linkfiles:
+                le = doc.createElement('linkfile')
+                le.setAttribute('src', l.src)
+                le.setAttribute('dest', l.dest)
+                e.appendChild(le)
+
+            default_groups = ['all', 'name:%s' % p.name, 'path:%s' % p.relpath]
+            egroups = [g for g in p.groups if g not in default_groups]
+            if egroups:
+                e.setAttribute('groups', ','.join(egroups))
+
+            for a in p.annotations:
+                if a.keep == "true":
+                    ae = doc.createElement('annotation')
+                    ae.setAttribute('name', a.name)
+                    ae.setAttribute('value', a.value)
+                    e.appendChild(ae)
+
+            if p.sync_c:
+                e.setAttribute('sync-c', 'true')
+
+            if p.sync_s:
+                e.setAttribute('sync-s', 'true')
+
+            if p.clone_depth:
+                e.setAttribute('clone-depth', str(p.clone_depth))
+
+            self._output_manifest_project_extras(p, e)
+
+            if p.subprojects:
+                subprojects = set(subp.name for subp in p.subprojects)
+                output_projects(p, e, list(sorted(subprojects)))
+
+        projects = set(p.name for p in self._paths.values() if not p.parent)
+        output_projects(None, root, list(sorted(projects)))
+
+        if self._repo_hooks_project:
+            root.appendChild(doc.createTextNode(''))
+            e = doc.createElement('repo-hooks')
+            e.setAttribute('in-project', self._repo_hooks_project.name)
+            e.setAttribute('enabled-list',
+                           ' '.join(self._repo_hooks_project.enabled_repo_hooks))
+            root.appendChild(e)
+
+        doc.writexml(fd, '', '  ', '\n', 'UTF-8')
+
+    def _output_manifest_project_extras(self, p, e):
+        """Manifests can modify e if they support extra project attributes."""
+        pass
+
+    @property
+    def paths(self):
+        self._Load()
+        return self._paths
+
+    @property
+    def projects(self):
+        self._Load()
+        return list(self._paths.values())
+
+    @property
+    def remotes(self):
+        self._Load()
+        return self._remotes
+
+    @property
+    def default(self):
+        self._Load()
+        return self._default
+
+    @property
+    def repo_hooks_project(self):
+        self._Load()
+        return self._repo_hooks_project
+
+    @property
+    def notice(self):
+        self._Load()
+        return self._notice
+
+    @property
+    def manifest_server(self):
+        self._Load()
+        return self._manifest_server
+
+    @property
+    def IsMirror(self):
+        return self.manifestProject.config.GetBoolean('repo.mirror')
+
+    @property
+    def IsArchive(self):
+        return self.manifestProject.config.GetBoolean('repo.archive')
+
+    def _Unload(self):
+        self._loaded = False
+        self._projects = {}
+        self._paths = {}
+        self._remotes = {}
+        self._default = None
+        self._repo_hooks_project = None
+        self._notice = None
+        self.branch = None
+        self._manifest_server = None
+
+    def _Load(self):
+        if not self._loaded:
+            m = self.manifestProject
+            b = m.GetBranch(m.CurrentBranch).merge
+            if b is not None and b.startswith(R_HEADS):
+                b = b[len(R_HEADS):]
+            self.branch = b
+
+            nodes = []
+            nodes.append(self._ParseManifestXml(self.manifestFile,
+                                                self.manifestProject.worktree))
+
+            local = os.path.join(self.repodir, LOCAL_MANIFEST_NAME)
+            if os.path.exists(local):
+                if not self.localManifestWarning:
+                    self.localManifestWarning = True
+                    print('warning: %s is deprecated; put local manifests in `%s` instead'
+                          % (LOCAL_MANIFEST_NAME, os.path.join(self.repodir, LOCAL_MANIFESTS_DIR_NAME)),
+                          file=sys.stderr)
+                nodes.append(self._ParseManifestXml(local, self.repodir))
+
+            local_dir = os.path.abspath(os.path.join(
+                self.repodir, LOCAL_MANIFESTS_DIR_NAME))
+            try:
+                for local_file in sorted(os.listdir(local_dir)):
+                    if local_file.endswith('.xml'):
+                        local = os.path.join(local_dir, local_file)
+                        nodes.append(self._ParseManifestXml(
+                            local, self.repodir))
+            except OSError:
+                pass
+
+            try:
+                self._ParseManifest(nodes)
+            except ManifestParseError as e:
+                # There was a problem parsing, unload ourselves in case they catch
+                # this error and try again later, we will show the correct
+                # error
+                self._Unload()
+                raise e
+
+            if self.IsMirror:
+                self._AddMetaProjectMirror(self.repoProject)
+                self._AddMetaProjectMirror(self.manifestProject)
+
+            self._loaded = True
+
+    def _ParseManifestXml(self, path, include_root):
+        try:
+            root = xml.dom.minidom.parse(path)
+        except (OSError, xml.parsers.expat.ExpatError) as e:
+            raise ManifestParseError(
+                "error parsing manifest %s: %s" % (path, e))
+
+        if not root or not root.childNodes:
+            raise ManifestParseError("no root node in %s" % (path,))
+
+        for manifest in root.childNodes:
+            if manifest.nodeName == 'manifest':
+                break
+        else:
+            raise ManifestParseError("no <manifest> in %s" % (path,))
+
+        nodes = []
+        for node in manifest.childNodes:  # pylint:disable=W0631
+                                          # We only get here if manifest is
+                                          # initialised
+            if node.nodeName == 'include':
+                name = self._reqatt(node, 'name')
+                fp = os.path.join(include_root, name)
+                if not os.path.isfile(fp):
+                    raise ManifestParseError("include %s doesn't exist or isn't a file"
+                                             % (name,))
+                try:
+                    nodes.extend(self._ParseManifestXml(fp, include_root))
+                # should isolate this to the exact exception, but that's
+                # tricky.  actual parsing implementation may vary.
+                except (KeyboardInterrupt, RuntimeError, SystemExit):
+                    raise
+                except Exception as e:
+                    raise ManifestParseError(
+                        "failed parsing included manifest %s: %s", (name, e))
+            else:
+                nodes.append(node)
+        return nodes
+
+    def _ParseManifest(self, node_list):
+        for node in itertools.chain(*node_list):
+            if node.nodeName == 'remote':
+                remote = self._ParseRemote(node)
+                if remote:
+                    if remote.name in self._remotes:
+                        if remote != self._remotes[remote.name]:
+                            raise ManifestParseError(
+                                'remote %s already exists with different attributes' %
+                                (remote.name))
+                    else:
+                        self._remotes[remote.name] = remote
+
+        for node in itertools.chain(*node_list):
+            if node.nodeName == 'default':
+                new_default = self._ParseDefault(node)
+                if self._default is None:
+                    self._default = new_default
+                elif new_default != self._default:
+                    raise ManifestParseError('duplicate default in %s' %
+                                             (self.manifestFile))
+
         if self._default is None:
-          self._default = new_default
-        elif new_default != self._default:
-          raise ManifestParseError('duplicate default in %s' %
-                                   (self.manifestFile))
-
-    if self._default is None:
-      self._default = _Default()
-
-    for node in itertools.chain(*node_list):
-      if node.nodeName == 'notice':
-        if self._notice is not None:
-          raise ManifestParseError(
-              'duplicate notice in %s' %
-              (self.manifestFile))
-        self._notice = self._ParseNotice(node)
-
-    for node in itertools.chain(*node_list):
-      if node.nodeName == 'manifest-server':
-        url = self._reqatt(node, 'url')
-        if self._manifest_server is not None:
-          raise ManifestParseError(
-              'duplicate manifest-server in %s' %
-              (self.manifestFile))
-        self._manifest_server = url
-
-    def recursively_add_projects(project):
-      projects = self._projects.setdefault(project.name, [])
-      if project.relpath is None:
-        raise ManifestParseError(
-            'missing path for %s in %s' %
-            (project.name, self.manifestFile))
-      if project.relpath in self._paths:
-        raise ManifestParseError(
-            'duplicate path %s in %s' %
-            (project.relpath, self.manifestFile))
-      self._paths[project.relpath] = project
-      projects.append(project)
-      for subproject in project.subprojects:
-        recursively_add_projects(subproject)
-
-    for node in itertools.chain(*node_list):
-      if node.nodeName == 'project':
-        project = self._ParseProject(node)
-        recursively_add_projects(project)
-      if node.nodeName == 'extend-project':
-        name = self._reqatt(node, 'name')
+            self._default = _Default()
+
+        for node in itertools.chain(*node_list):
+            if node.nodeName == 'notice':
+                if self._notice is not None:
+                    raise ManifestParseError(
+                        'duplicate notice in %s' %
+                        (self.manifestFile))
+                self._notice = self._ParseNotice(node)
+
+        for node in itertools.chain(*node_list):
+            if node.nodeName == 'manifest-server':
+                url = self._reqatt(node, 'url')
+                if self._manifest_server is not None:
+                    raise ManifestParseError(
+                        'duplicate manifest-server in %s' %
+                        (self.manifestFile))
+                self._manifest_server = url
+
+        def recursively_add_projects(project):
+            projects = self._projects.setdefault(project.name, [])
+            if project.relpath is None:
+                raise ManifestParseError(
+                    'missing path for %s in %s' %
+                    (project.name, self.manifestFile))
+            if project.relpath in self._paths:
+                raise ManifestParseError(
+                    'duplicate path %s in %s' %
+                    (project.relpath, self.manifestFile))
+            self._paths[project.relpath] = project
+            projects.append(project)
+            for subproject in project.subprojects:
+                recursively_add_projects(subproject)
+
+        for node in itertools.chain(*node_list):
+            if node.nodeName == 'project':
+                project = self._ParseProject(node)
+                recursively_add_projects(project)
+            if node.nodeName == 'extend-project':
+                name = self._reqatt(node, 'name')
+
+                if name not in self._projects:
+                    raise ManifestParseError('extend-project element specifies non-existent '
+                                             'project: %s' % name)
+
+                path = node.getAttribute('path')
+                groups = node.getAttribute('groups')
+                if groups:
+                    groups = self._ParseGroups(groups)
+
+                for p in self._projects[name]:
+                    if path and p.relpath != path:
+                        continue
+                    if groups:
+                        p.groups.extend(groups)
+            if node.nodeName == 'repo-hooks':
+                # Get the name of the project and the (space-separated) list of
+                # enabled.
+                repo_hooks_project = self._reqatt(node, 'in-project')
+                enabled_repo_hooks = self._reqatt(node, 'enabled-list').split()
+
+                # Only one project can be the hooks project
+                if self._repo_hooks_project is not None:
+                    raise ManifestParseError(
+                        'duplicate repo-hooks in %s' %
+                        (self.manifestFile))
+
+                # Store a reference to the Project.
+                try:
+                    repo_hooks_projects = self._projects[repo_hooks_project]
+                except KeyError:
+                    raise ManifestParseError(
+                        'project %s not found for repo-hooks' %
+                        (repo_hooks_project))
+
+                if len(repo_hooks_projects) != 1:
+                    raise ManifestParseError(
+                        'internal error parsing repo-hooks in %s' %
+                        (self.manifestFile))
+                self._repo_hooks_project = repo_hooks_projects[0]
+
+                # Store the enabled hooks in the Project object.
+                self._repo_hooks_project.enabled_repo_hooks = enabled_repo_hooks
+            if node.nodeName == 'remove-project':
+                name = self._reqatt(node, 'name')
+
+                if name not in self._projects:
+                    raise ManifestParseError('remove-project element specifies non-existent '
+                                             'project: %s' % name)
+
+                for p in self._projects[name]:
+                    del self._paths[p.relpath]
+                del self._projects[name]
+
+                # If the manifest removes the hooks project, treat it as if it deleted
+                # the repo-hooks element too.
+                if self._repo_hooks_project and (self._repo_hooks_project.name == name):
+                    self._repo_hooks_project = None
+
+    def _AddMetaProjectMirror(self, m):
+        name = None
+        m_url = m.GetRemote(m.remote.name).url
+        if m_url.endswith('/.git'):
+            raise ManifestParseError('refusing to mirror %s' % m_url)
+
+        if self._default and self._default.remote:
+            url = self._default.remote.resolvedFetchUrl
+            if not url.endswith('/'):
+                url += '/'
+            if m_url.startswith(url):
+                remote = self._default.remote
+                name = m_url[len(url):]
+
+        if name is None:
+            s = m_url.rindex('/') + 1
+            manifestUrl = self.manifestProject.config.GetString(
+                'remote.origin.url')
+            remote = _XmlRemote('origin', fetch=m_url[
+                                :s], manifestUrl=manifestUrl)
+            name = m_url[s:]
+
+        if name.endswith('.git'):
+            name = name[:-4]
 
         if name not in self._projects:
-          raise ManifestParseError('extend-project element specifies non-existent '
-                                   'project: %s' % name)
+            m.PreSync()
+            gitdir = os.path.join(self.topdir, '%s.git' % name)
+            project = Project(manifest=self,
+                              name=name,
+                              remote=remote.ToRemoteSpec(name),
+                              gitdir=gitdir,
+                              objdir=gitdir,
+                              worktree=None,
+                              relpath=name or None,
+                              revisionExpr=m.revisionExpr,
+                              revisionId=None)
+            self._projects[project.name] = [project]
+            self._paths[project.relpath] = project
+
+    def _ParseRemote(self, node):
+        """
+        reads a <remote> element from the manifest file
+        """
+        name = self._reqatt(node, 'name')
+        alias = node.getAttribute('alias')
+        if alias == '':
+            alias = None
+        fetch = self._reqatt(node, 'fetch')
+        pushUrl = node.getAttribute('pushurl')
+        if pushUrl == '':
+            pushUrl = None
+        review = node.getAttribute('review')
+        if review == '':
+            review = None
+        revision = node.getAttribute('revision')
+        if revision == '':
+            revision = None
+        manifestUrl = self.manifestProject.config.GetString(
+            'remote.origin.url')
+        return _XmlRemote(name, alias, fetch, pushUrl, manifestUrl, review, revision)
+
+    def _ParseDefault(self, node):
+        """
+        reads a <default> element from the manifest file
+        """
+        d = _Default()
+        d.remote = self._get_remote(node)
+        d.revisionExpr = node.getAttribute('revision')
+        if d.revisionExpr == '':
+            d.revisionExpr = None
+
+        d.destBranchExpr = node.getAttribute('dest-branch') or None
+
+        sync_j = node.getAttribute('sync-j')
+        if sync_j == '' or sync_j is None:
+            d.sync_j = 1
+        else:
+            d.sync_j = int(sync_j)
 
-        path = node.getAttribute('path')
-        groups = node.getAttribute('groups')
-        if groups:
-          groups = self._ParseGroups(groups)
-
-        for p in self._projects[name]:
-          if path and p.relpath != path:
-            continue
-          if groups:
-            p.groups.extend(groups)
-      if node.nodeName == 'repo-hooks':
-        # Get the name of the project and the (space-separated) list of enabled.
-        repo_hooks_project = self._reqatt(node, 'in-project')
-        enabled_repo_hooks = self._reqatt(node, 'enabled-list').split()
-
-        # Only one project can be the hooks project
-        if self._repo_hooks_project is not None:
-          raise ManifestParseError(
-              'duplicate repo-hooks in %s' %
-              (self.manifestFile))
-
-        # Store a reference to the Project.
-        try:
-          repo_hooks_projects = self._projects[repo_hooks_project]
-        except KeyError:
-          raise ManifestParseError(
-              'project %s not found for repo-hooks' %
-              (repo_hooks_project))
-
-        if len(repo_hooks_projects) != 1:
-          raise ManifestParseError(
-              'internal error parsing repo-hooks in %s' %
-              (self.manifestFile))
-        self._repo_hooks_project = repo_hooks_projects[0]
-
-        # Store the enabled hooks in the Project object.
-        self._repo_hooks_project.enabled_repo_hooks = enabled_repo_hooks
-      if node.nodeName == 'remove-project':
+        sync_c = node.getAttribute('sync-c')
+        if not sync_c:
+            d.sync_c = False
+        else:
+            d.sync_c = sync_c.lower() in ("yes", "true", "1")
+
+        sync_s = node.getAttribute('sync-s')
+        if not sync_s:
+            d.sync_s = False
+        else:
+            d.sync_s = sync_s.lower() in ("yes", "true", "1")
+        return d
+
+    def _ParseNotice(self, node):
+        """
+        reads a <notice> element from the manifest file
+
+        The <notice> element is distinct from other tags in the XML in that the
+        data is conveyed between the start and end tag (it's not an empty-element
+        tag).
+
+        The white space (carriage returns, indentation) for the notice element is
+        relevant and is parsed in a way that is based on how python docstrings work.
+        In fact, the code is remarkably similar to here:
+          http://www.python.org/dev/peps/pep-0257/
+        """
+        # Get the data out of the node...
+        notice = node.childNodes[0].data
+
+        # Figure out minimum indentation, skipping the first line (the same line
+        # as the <notice> tag)...
+        minIndent = sys.maxsize
+        lines = notice.splitlines()
+        for line in lines[1:]:
+            lstrippedLine = line.lstrip()
+            if lstrippedLine:
+                indent = len(line) - len(lstrippedLine)
+                minIndent = min(indent, minIndent)
+
+        # Strip leading / trailing blank lines and also indentation.
+        cleanLines = [lines[0].strip()]
+        for line in lines[1:]:
+            cleanLines.append(line[minIndent:].rstrip())
+
+        # Clear completely blank lines from front and back...
+        while cleanLines and not cleanLines[0]:
+            del cleanLines[0]
+        while cleanLines and not cleanLines[-1]:
+            del cleanLines[-1]
+
+        return '\n'.join(cleanLines)
+
+    def _JoinName(self, parent_name, name):
+        return os.path.join(parent_name, name)
+
+    def _UnjoinName(self, parent_name, name):
+        return os.path.relpath(name, parent_name)
+
+    def _ParseProject(self, node, parent=None, **extra_proj_attrs):
+        """
+        reads a <project> element from the manifest file
+        """
         name = self._reqatt(node, 'name')
+        if parent:
+            name = self._JoinName(parent.name, name)
+
+        remote = self._get_remote(node)
+        if remote is None:
+            remote = self._default.remote
+        if remote is None:
+            raise ManifestParseError("no remote for project %s within %s" %
+                                     (name, self.manifestFile))
+
+        revisionExpr = node.getAttribute('revision') or remote.revision
+        if not revisionExpr:
+            revisionExpr = self._default.revisionExpr
+        if not revisionExpr:
+            raise ManifestParseError("no revision for project %s within %s" %
+                                     (name, self.manifestFile))
 
-        if name not in self._projects:
-          raise ManifestParseError('remove-project element specifies non-existent '
-                                   'project: %s' % name)
-
-        for p in self._projects[name]:
-          del self._paths[p.relpath]
-        del self._projects[name]
-
-        # If the manifest removes the hooks project, treat it as if it deleted
-        # the repo-hooks element too.
-        if self._repo_hooks_project and (self._repo_hooks_project.name == name):
-          self._repo_hooks_project = None
-
-
-  def _AddMetaProjectMirror(self, m):
-    name = None
-    m_url = m.GetRemote(m.remote.name).url
-    if m_url.endswith('/.git'):
-      raise ManifestParseError('refusing to mirror %s' % m_url)
-
-    if self._default and self._default.remote:
-      url = self._default.remote.resolvedFetchUrl
-      if not url.endswith('/'):
-        url += '/'
-      if m_url.startswith(url):
-        remote = self._default.remote
-        name = m_url[len(url):]
-
-    if name is None:
-      s = m_url.rindex('/') + 1
-      manifestUrl = self.manifestProject.config.GetString('remote.origin.url')
-      remote = _XmlRemote('origin', fetch=m_url[:s], manifestUrl=manifestUrl)
-      name = m_url[s:]
-
-    if name.endswith('.git'):
-      name = name[:-4]
-
-    if name not in self._projects:
-      m.PreSync()
-      gitdir = os.path.join(self.topdir, '%s.git' % name)
-      project = Project(manifest = self,
-                        name = name,
-                        remote = remote.ToRemoteSpec(name),
-                        gitdir = gitdir,
-                        objdir = gitdir,
-                        worktree = None,
-                        relpath = name or None,
-                        revisionExpr = m.revisionExpr,
-                        revisionId = None)
-      self._projects[project.name] = [project]
-      self._paths[project.relpath] = project
-
-  def _ParseRemote(self, node):
-    """
-    reads a <remote> element from the manifest file
-    """
-    name = self._reqatt(node, 'name')
-    alias = node.getAttribute('alias')
-    if alias == '':
-      alias = None
-    fetch = self._reqatt(node, 'fetch')
-    pushUrl = node.getAttribute('pushurl')
-    if pushUrl == '':
-      pushUrl = None
-    review = node.getAttribute('review')
-    if review == '':
-      review = None
-    revision = node.getAttribute('revision')
-    if revision == '':
-      revision = None
-    manifestUrl = self.manifestProject.config.GetString('remote.origin.url')
-    return _XmlRemote(name, alias, fetch, pushUrl, manifestUrl, review, revision)
-
-  def _ParseDefault(self, node):
-    """
-    reads a <default> element from the manifest file
-    """
-    d = _Default()
-    d.remote = self._get_remote(node)
-    d.revisionExpr = node.getAttribute('revision')
-    if d.revisionExpr == '':
-      d.revisionExpr = None
-
-    d.destBranchExpr = node.getAttribute('dest-branch') or None
-
-    sync_j = node.getAttribute('sync-j')
-    if sync_j == '' or sync_j is None:
-      d.sync_j = 1
-    else:
-      d.sync_j = int(sync_j)
-
-    sync_c = node.getAttribute('sync-c')
-    if not sync_c:
-      d.sync_c = False
-    else:
-      d.sync_c = sync_c.lower() in ("yes", "true", "1")
-
-    sync_s = node.getAttribute('sync-s')
-    if not sync_s:
-      d.sync_s = False
-    else:
-      d.sync_s = sync_s.lower() in ("yes", "true", "1")
-    return d
-
-  def _ParseNotice(self, node):
-    """
-    reads a <notice> element from the manifest file
-
-    The <notice> element is distinct from other tags in the XML in that the
-    data is conveyed between the start and end tag (it's not an empty-element
-    tag).
-
-    The white space (carriage returns, indentation) for the notice element is
-    relevant and is parsed in a way that is based on how python docstrings work.
-    In fact, the code is remarkably similar to here:
-      http://www.python.org/dev/peps/pep-0257/
-    """
-    # Get the data out of the node...
-    notice = node.childNodes[0].data
-
-    # Figure out minimum indentation, skipping the first line (the same line
-    # as the <notice> tag)...
-    minIndent = sys.maxsize
-    lines = notice.splitlines()
-    for line in lines[1:]:
-      lstrippedLine = line.lstrip()
-      if lstrippedLine:
-        indent = len(line) - len(lstrippedLine)
-        minIndent = min(indent, minIndent)
-
-    # Strip leading / trailing blank lines and also indentation.
-    cleanLines = [lines[0].strip()]
-    for line in lines[1:]:
-      cleanLines.append(line[minIndent:].rstrip())
-
-    # Clear completely blank lines from front and back...
-    while cleanLines and not cleanLines[0]:
-      del cleanLines[0]
-    while cleanLines and not cleanLines[-1]:
-      del cleanLines[-1]
-
-    return '\n'.join(cleanLines)
-
-  def _JoinName(self, parent_name, name):
-    return os.path.join(parent_name, name)
-
-  def _UnjoinName(self, parent_name, name):
-    return os.path.relpath(name, parent_name)
-
-  def _ParseProject(self, node, parent = None, **extra_proj_attrs):
-    """
-    reads a <project> element from the manifest file
-    """
-    name = self._reqatt(node, 'name')
-    if parent:
-      name = self._JoinName(parent.name, name)
-
-    remote = self._get_remote(node)
-    if remote is None:
-      remote = self._default.remote
-    if remote is None:
-      raise ManifestParseError("no remote for project %s within %s" %
-            (name, self.manifestFile))
-
-    revisionExpr = node.getAttribute('revision') or remote.revision
-    if not revisionExpr:
-      revisionExpr = self._default.revisionExpr
-    if not revisionExpr:
-      raise ManifestParseError("no revision for project %s within %s" %
-            (name, self.manifestFile))
-
-    path = node.getAttribute('path')
-    if not path:
-      path = name
-    if path.startswith('/'):
-      raise ManifestParseError("project %s path cannot be absolute in %s" %
-            (name, self.manifestFile))
-
-    rebase = node.getAttribute('rebase')
-    if not rebase:
-      rebase = True
-    else:
-      rebase = rebase.lower() in ("yes", "true", "1")
-
-    sync_c = node.getAttribute('sync-c')
-    if not sync_c:
-      sync_c = False
-    else:
-      sync_c = sync_c.lower() in ("yes", "true", "1")
-
-    sync_s = node.getAttribute('sync-s')
-    if not sync_s:
-      sync_s = self._default.sync_s
-    else:
-      sync_s = sync_s.lower() in ("yes", "true", "1")
-
-    clone_depth = node.getAttribute('clone-depth')
-    if clone_depth:
-      try:
-        clone_depth = int(clone_depth)
-        if  clone_depth <= 0:
-          raise ValueError()
-      except ValueError:
-        raise ManifestParseError('invalid clone-depth %s in %s' %
-                                 (clone_depth, self.manifestFile))
-
-    dest_branch = node.getAttribute('dest-branch') or self._default.destBranchExpr
-
-    upstream = node.getAttribute('upstream')
-
-    groups = ''
-    if node.hasAttribute('groups'):
-      groups = node.getAttribute('groups')
-    groups = self._ParseGroups(groups)
-
-    if parent is None:
-      relpath, worktree, gitdir, objdir = self.GetProjectPaths(name, path)
-    else:
-      relpath, worktree, gitdir, objdir = \
-          self.GetSubprojectPaths(parent, name, path)
-
-    default_groups = ['all', 'name:%s' % name, 'path:%s' % relpath]
-    groups.extend(set(default_groups).difference(groups))
-
-    if self.IsMirror and node.hasAttribute('force-path'):
-      if node.getAttribute('force-path').lower() in ("yes", "true", "1"):
-        gitdir = os.path.join(self.topdir, '%s.git' % path)
-
-    project = Project(manifest = self,
-                      name = name,
-                      remote = remote.ToRemoteSpec(name),
-                      gitdir = gitdir,
-                      objdir = objdir,
-                      worktree = worktree,
-                      relpath = relpath,
-                      revisionExpr = revisionExpr,
-                      revisionId = None,
-                      rebase = rebase,
-                      groups = groups,
-                      sync_c = sync_c,
-                      sync_s = sync_s,
-                      clone_depth = clone_depth,
-                      upstream = upstream,
-                      parent = parent,
-                      dest_branch = dest_branch,
-                      **extra_proj_attrs)
-
-    for n in node.childNodes:
-      if n.nodeName == 'copyfile':
-        self._ParseCopyFile(project, n)
-      if n.nodeName == 'linkfile':
-        self._ParseLinkFile(project, n)
-      if n.nodeName == 'annotation':
-        self._ParseAnnotation(project, n)
-      if n.nodeName == 'project':
-        project.subprojects.append(self._ParseProject(n, parent = project))
-
-    return project
-
-  def GetProjectPaths(self, name, path):
-    relpath = path
-    if self.IsMirror:
-      worktree = None
-      gitdir = os.path.join(self.topdir, '%s.git' % name)
-      objdir = gitdir
-    else:
-      worktree = os.path.join(self.topdir, path).replace('\\', '/')
-      gitdir = os.path.join(self.repodir, 'projects', '%s.git' % path)
-      objdir = os.path.join(self.repodir, 'project-objects', '%s.git' % name)
-    return relpath, worktree, gitdir, objdir
-
-  def GetProjectsWithName(self, name):
-    return self._projects.get(name, [])
-
-  def GetSubprojectName(self, parent, submodule_path):
-    return os.path.join(parent.name, submodule_path)
-
-  def _JoinRelpath(self, parent_relpath, relpath):
-    return os.path.join(parent_relpath, relpath)
-
-  def _UnjoinRelpath(self, parent_relpath, relpath):
-    return os.path.relpath(relpath, parent_relpath)
-
-  def GetSubprojectPaths(self, parent, name, path):
-    relpath = self._JoinRelpath(parent.relpath, path)
-    gitdir = os.path.join(parent.gitdir, 'subprojects', '%s.git' % path)
-    objdir = os.path.join(parent.gitdir, 'subproject-objects', '%s.git' % name)
-    if self.IsMirror:
-      worktree = None
-    else:
-      worktree = os.path.join(parent.worktree, path).replace('\\', '/')
-    return relpath, worktree, gitdir, objdir
-
-  def _ParseCopyFile(self, project, node):
-    src = self._reqatt(node, 'src')
-    dest = self._reqatt(node, 'dest')
-    if not self.IsMirror:
-      # src is project relative;
-      # dest is relative to the top of the tree
-      project.AddCopyFile(src, dest, os.path.join(self.topdir, dest))
-
-  def _ParseLinkFile(self, project, node):
-    src = self._reqatt(node, 'src')
-    dest = self._reqatt(node, 'dest')
-    if not self.IsMirror:
-      # src is project relative;
-      # dest is relative to the top of the tree
-      project.AddLinkFile(src, dest, os.path.join(self.topdir, dest))
-
-  def _ParseAnnotation(self, project, node):
-    name = self._reqatt(node, 'name')
-    value = self._reqatt(node, 'value')
-    try:
-      keep = self._reqatt(node, 'keep').lower()
-    except ManifestParseError:
-      keep = "true"
-    if keep != "true" and keep != "false":
-      raise ManifestParseError('optional "keep" attribute must be '
-            '"true" or "false"')
-    project.AddAnnotation(name, value, keep)
-
-  def _get_remote(self, node):
-    name = node.getAttribute('remote')
-    if not name:
-      return None
-
-    v = self._remotes.get(name)
-    if not v:
-      raise ManifestParseError("remote %s not defined in %s" %
-            (name, self.manifestFile))
-    return v
-
-  def _reqatt(self, node, attname):
-    """
-    reads a required attribute from the node.
-    """
-    v = node.getAttribute(attname)
-    if not v:
-      raise ManifestParseError("no %s in <%s> within %s" %
-            (attname, node.nodeName, self.manifestFile))
-    return v
-
-  def projectsDiff(self, manifest):
-    """return the projects differences between two manifests.
-
-    The diff will be from self to given manifest.
-
-    """
-    fromProjects = self.paths
-    toProjects = manifest.paths
-
-    fromKeys = sorted(fromProjects.keys())
-    toKeys = sorted(toProjects.keys())
-
-    diff = {'added': [], 'removed': [], 'changed': [], 'unreachable': []}
-
-    for proj in fromKeys:
-      if not proj in toKeys:
-        diff['removed'].append(fromProjects[proj])
-      else:
-        fromProj = fromProjects[proj]
-        toProj = toProjects[proj]
-        try:
-          fromRevId = fromProj.GetCommitRevisionId()
-          toRevId = toProj.GetCommitRevisionId()
-        except ManifestInvalidRevisionError:
-          diff['unreachable'].append((fromProj, toProj))
+        path = node.getAttribute('path')
+        if not path:
+            path = name
+        if path.startswith('/'):
+            raise ManifestParseError("project %s path cannot be absolute in %s" %
+                                     (name, self.manifestFile))
+
+        rebase = node.getAttribute('rebase')
+        if not rebase:
+            rebase = True
         else:
-          if fromRevId != toRevId:
-            diff['changed'].append((fromProj, toProj))
-        toKeys.remove(proj)
+            rebase = rebase.lower() in ("yes", "true", "1")
 
-    for proj in toKeys:
-      diff['added'].append(toProjects[proj])
+        sync_c = node.getAttribute('sync-c')
+        if not sync_c:
+            sync_c = False
+        else:
+            sync_c = sync_c.lower() in ("yes", "true", "1")
 
-    return diff
+        sync_s = node.getAttribute('sync-s')
+        if not sync_s:
+            sync_s = self._default.sync_s
+        else:
+            sync_s = sync_s.lower() in ("yes", "true", "1")
+
+        clone_depth = node.getAttribute('clone-depth')
+        if clone_depth:
+            try:
+                clone_depth = int(clone_depth)
+                if clone_depth <= 0:
+                    raise ValueError()
+            except ValueError:
+                raise ManifestParseError('invalid clone-depth %s in %s' %
+                                         (clone_depth, self.manifestFile))
+
+        dest_branch = node.getAttribute(
+            'dest-branch') or self._default.destBranchExpr
+
+        upstream = node.getAttribute('upstream')
+
+        groups = ''
+        if node.hasAttribute('groups'):
+            groups = node.getAttribute('groups')
+        groups = self._ParseGroups(groups)
+
+        if parent is None:
+            relpath, worktree, gitdir, objdir = self.GetProjectPaths(
+                name, path)
+        else:
+            relpath, worktree, gitdir, objdir = \
+                self.GetSubprojectPaths(parent, name, path)
+
+        default_groups = ['all', 'name:%s' % name, 'path:%s' % relpath]
+        groups.extend(set(default_groups).difference(groups))
+
+        if self.IsMirror and node.hasAttribute('force-path'):
+            if node.getAttribute('force-path').lower() in ("yes", "true", "1"):
+                gitdir = os.path.join(self.topdir, '%s.git' % path)
+
+        project = Project(manifest=self,
+                          name=name,
+                          remote=remote.ToRemoteSpec(name),
+                          gitdir=gitdir,
+                          objdir=objdir,
+                          worktree=worktree,
+                          relpath=relpath,
+                          revisionExpr=revisionExpr,
+                          revisionId=None,
+                          rebase=rebase,
+                          groups=groups,
+                          sync_c=sync_c,
+                          sync_s=sync_s,
+                          clone_depth=clone_depth,
+                          upstream=upstream,
+                          parent=parent,
+                          dest_branch=dest_branch,
+                          **extra_proj_attrs)
+
+        for n in node.childNodes:
+            if n.nodeName == 'copyfile':
+                self._ParseCopyFile(project, n)
+            if n.nodeName == 'linkfile':
+                self._ParseLinkFile(project, n)
+            if n.nodeName == 'annotation':
+                self._ParseAnnotation(project, n)
+            if n.nodeName == 'project':
+                project.subprojects.append(
+                    self._ParseProject(n, parent=project))
+
+        return project
+
+    def GetProjectPaths(self, name, path):
+        relpath = path
+        if self.IsMirror:
+            worktree = None
+            gitdir = os.path.join(self.topdir, '%s.git' % name)
+            objdir = gitdir
+        else:
+            worktree = os.path.join(self.topdir, path).replace('\\', '/')
+            gitdir = os.path.join(self.repodir, 'projects', '%s.git' % path)
+            objdir = os.path.join(
+                self.repodir, 'project-objects', '%s.git' % name)
+        return relpath, worktree, gitdir, objdir
 
+    def GetProjectsWithName(self, name):
+        return self._projects.get(name, [])
 
-class GitcManifest(XmlManifest):
+    def GetSubprojectName(self, parent, submodule_path):
+        return os.path.join(parent.name, submodule_path)
+
+    def _JoinRelpath(self, parent_relpath, relpath):
+        return os.path.join(parent_relpath, relpath)
 
-  def __init__(self, repodir, gitc_client_name):
-    """Initialize the GitcManifest object."""
-    super(GitcManifest, self).__init__(repodir)
-    self.isGitcClient = True
-    self.gitc_client_name = gitc_client_name
-    self.gitc_client_dir = os.path.join(gitc_utils.get_gitc_manifest_dir(),
-                                        gitc_client_name)
-    self.manifestFile = os.path.join(self.gitc_client_dir, '.manifest')
-
-  def _ParseProject(self, node, parent = None):
-    """Override _ParseProject and add support for GITC specific attributes."""
-    return super(GitcManifest, self)._ParseProject(
-        node, parent=parent, old_revision=node.getAttribute('old-revision'))
-
-  def _output_manifest_project_extras(self, p, e):
-    """Output GITC Specific Project attributes"""
-    if p.old_revision:
-      e.setAttribute('old-revision', str(p.old_revision))
+    def _UnjoinRelpath(self, parent_relpath, relpath):
+        return os.path.relpath(relpath, parent_relpath)
+
+    def GetSubprojectPaths(self, parent, name, path):
+        relpath = self._JoinRelpath(parent.relpath, path)
+        gitdir = os.path.join(parent.gitdir, 'subprojects', '%s.git' % path)
+        objdir = os.path.join(
+            parent.gitdir, 'subproject-objects', '%s.git' % name)
+        if self.IsMirror:
+            worktree = None
+        else:
+            worktree = os.path.join(parent.worktree, path).replace('\\', '/')
+        return relpath, worktree, gitdir, objdir
+
+    def _ParseCopyFile(self, project, node):
+        src = self._reqatt(node, 'src')
+        dest = self._reqatt(node, 'dest')
+        if not self.IsMirror:
+            # src is project relative;
+            # dest is relative to the top of the tree
+            project.AddCopyFile(src, dest, os.path.join(self.topdir, dest))
+
+    def _ParseLinkFile(self, project, node):
+        src = self._reqatt(node, 'src')
+        dest = self._reqatt(node, 'dest')
+        if not self.IsMirror:
+            # src is project relative;
+            # dest is relative to the top of the tree
+            project.AddLinkFile(src, dest, os.path.join(self.topdir, dest))
+
+    def _ParseAnnotation(self, project, node):
+        name = self._reqatt(node, 'name')
+        value = self._reqatt(node, 'value')
+        try:
+            keep = self._reqatt(node, 'keep').lower()
+        except ManifestParseError:
+            keep = "true"
+        if keep != "true" and keep != "false":
+            raise ManifestParseError('optional "keep" attribute must be '
+                                     '"true" or "false"')
+        project.AddAnnotation(name, value, keep)
+
+    def _get_remote(self, node):
+        name = node.getAttribute('remote')
+        if not name:
+            return None
+
+        v = self._remotes.get(name)
+        if not v:
+            raise ManifestParseError("remote %s not defined in %s" %
+                                     (name, self.manifestFile))
+        return v
+
+    def _reqatt(self, node, attname):
+        """
+        reads a required attribute from the node.
+        """
+        v = node.getAttribute(attname)
+        if not v:
+            raise ManifestParseError("no %s in <%s> within %s" %
+                                     (attname, node.nodeName, self.manifestFile))
+        return v
+
+    def projectsDiff(self, manifest):
+        """return the projects differences between two manifests.
+
+        The diff will be from self to given manifest.
+
+        """
+        fromProjects = self.paths
+        toProjects = manifest.paths
+
+        fromKeys = sorted(fromProjects.keys())
+        toKeys = sorted(toProjects.keys())
+
+        diff = {'added': [], 'removed': [], 'changed': [], 'unreachable': []}
+
+        for proj in fromKeys:
+            if not proj in toKeys:
+                diff['removed'].append(fromProjects[proj])
+            else:
+                fromProj = fromProjects[proj]
+                toProj = toProjects[proj]
+                try:
+                    fromRevId = fromProj.GetCommitRevisionId()
+                    toRevId = toProj.GetCommitRevisionId()
+                except ManifestInvalidRevisionError:
+                    diff['unreachable'].append((fromProj, toProj))
+                else:
+                    if fromRevId != toRevId:
+                        diff['changed'].append((fromProj, toProj))
+                toKeys.remove(proj)
+
+        for proj in toKeys:
+            diff['added'].append(toProjects[proj])
+
+        return diff
+
+
+class GitcManifest(XmlManifest):
 
+    def __init__(self, repodir, gitc_client_name):
+        """Initialize the GitcManifest object."""
+        super(GitcManifest, self).__init__(repodir)
+        self.isGitcClient = True
+        self.gitc_client_name = gitc_client_name
+        self.gitc_client_dir = os.path.join(gitc_utils.get_gitc_manifest_dir(),
+                                            gitc_client_name)
+        self.manifestFile = os.path.join(self.gitc_client_dir, '.manifest')
+
+    def _ParseProject(self, node, parent=None):
+        """Override _ParseProject and add support for GITC specific attributes."""
+        return super(GitcManifest, self)._ParseProject(
+            node, parent=parent, old_revision=node.getAttribute('old-revision'))
+
+    def _output_manifest_project_extras(self, p, e):
+        """Output GITC Specific Project attributes"""
+        if p.old_revision:
+            e.setAttribute('old-revision', str(p.old_revision))
diff --git a/pager.py b/pager.py
index c621141..57ce394 100755
--- a/pager.py
+++ b/pager.py
@@ -20,66 +20,69 @@ import sys
 
 active = False
 
+
 def RunPager(globalConfig):
-  global active
-
-  if not os.isatty(0) or not os.isatty(1):
-    return
-  pager = _SelectPager(globalConfig)
-  if pager == '' or pager == 'cat':
-    return
-
-  # This process turns into the pager; a child it forks will
-  # do the real processing and output back to the pager. This
-  # is necessary to keep the pager in control of the tty.
-  #
-  try:
-    r, w = os.pipe()
-    pid = os.fork()
-    if not pid:
-      os.dup2(w, 1)
-      os.dup2(w, 2)
-      os.close(r)
-      os.close(w)
-      active = True
-      return
-
-    os.dup2(r, 0)
-    os.close(r)
-    os.close(w)
-
-    _BecomePager(pager)
-  except Exception:
-    print("fatal: cannot start pager '%s'" % pager, file=sys.stderr)
-    sys.exit(255)
+    global active
+
+    if not os.isatty(0) or not os.isatty(1):
+        return
+    pager = _SelectPager(globalConfig)
+    if pager == '' or pager == 'cat':
+        return
+
+    # This process turns into the pager; a child it forks will
+    # do the real processing and output back to the pager. This
+    # is necessary to keep the pager in control of the tty.
+    #
+    try:
+        r, w = os.pipe()
+        pid = os.fork()
+        if not pid:
+            os.dup2(w, 1)
+            os.dup2(w, 2)
+            os.close(r)
+            os.close(w)
+            active = True
+            return
+
+        os.dup2(r, 0)
+        os.close(r)
+        os.close(w)
+
+        _BecomePager(pager)
+    except Exception:
+        print("fatal: cannot start pager '%s'" % pager, file=sys.stderr)
+        sys.exit(255)
+
 
 def _SelectPager(globalConfig):
-  try:
-    return os.environ['GIT_PAGER']
-  except KeyError:
-    pass
+    try:
+        return os.environ['GIT_PAGER']
+    except KeyError:
+        pass
+
+    pager = globalConfig.GetString('core.pager')
+    if pager:
+        return pager
 
-  pager = globalConfig.GetString('core.pager')
-  if pager:
-    return pager
+    try:
+        return os.environ['PAGER']
+    except KeyError:
+        pass
 
-  try:
-    return os.environ['PAGER']
-  except KeyError:
-    pass
+    return 'less'
 
-  return 'less'
 
 def _BecomePager(pager):
-  # Delaying execution of the pager until we have output
-  # ready works around a long-standing bug in popularly
-  # available versions of 'less', a better 'more'.
-  #
-  _a, _b, _c = select.select([0], [], [0])
-
-  os.environ['LESS'] = 'FRSX'
-
-  try:
-    os.execvp(pager, [pager])
-  except OSError:
-    os.execv('/bin/sh', ['sh', '-c', pager])
+    # Delaying execution of the pager until we have output
+    # ready works around a long-standing bug in popularly
+    # available versions of 'less', a better 'more'.
+    #
+    _a, _b, _c = select.select([0], [], [0])
+
+    os.environ['LESS'] = 'FRSX'
+
+    try:
+        os.execvp(pager, [pager])
+    except OSError:
+        os.execv('/bin/sh', ['sh', '-c', pager])
diff --git a/progress.py b/progress.py
index d948654..4c3a012 100644
--- a/progress.py
+++ b/progress.py
@@ -20,59 +20,61 @@ from trace import IsTrace
 
 _NOT_TTY = not os.isatty(2)
 
+
 class Progress(object):
-  def __init__(self, title, total=0, units=''):
-    self._title = title
-    self._total = total
-    self._done = 0
-    self._lastp = -1
-    self._start = time()
-    self._show = False
-    self._units = units
 
-  def update(self, inc=1):
-    self._done += inc
+    def __init__(self, title, total=0, units=''):
+        self._title = title
+        self._total = total
+        self._done = 0
+        self._lastp = -1
+        self._start = time()
+        self._show = False
+        self._units = units
+
+    def update(self, inc=1):
+        self._done += inc
 
-    if _NOT_TTY or IsTrace():
-      return
+        if _NOT_TTY or IsTrace():
+            return
 
-    if not self._show:
-      if 0.5 <= time() - self._start:
-        self._show = True
-      else:
-        return
+        if not self._show:
+            if 0.5 <= time() - self._start:
+                self._show = True
+            else:
+                return
 
-    if self._total <= 0:
-      sys.stderr.write('\r%s: %d, ' % (
-        self._title,
-        self._done))
-      sys.stderr.flush()
-    else:
-      p = (100 * self._done) / self._total
+        if self._total <= 0:
+            sys.stderr.write('\r%s: %d, ' % (
+              self._title,
+              self._done))
+            sys.stderr.flush()
+        else:
+            p = (100 * self._done) / self._total
 
-      if self._lastp != p:
-        self._lastp = p
-        sys.stderr.write('\r%s: %3d%% (%d%s/%d%s)  ' % (
-          self._title,
-          p,
-          self._done, self._units,
-          self._total, self._units))
-        sys.stderr.flush()
+            if self._lastp != p:
+                self._lastp = p
+                sys.stderr.write('\r%s: %3d%% (%d%s/%d%s)  ' % (
+                  self._title,
+                  p,
+                  self._done, self._units,
+                  self._total, self._units))
+                sys.stderr.flush()
 
-  def end(self):
-    if _NOT_TTY or IsTrace() or not self._show:
-      return
+    def end(self):
+        if _NOT_TTY or IsTrace() or not self._show:
+            return
 
-    if self._total <= 0:
-      sys.stderr.write('\r%s: %d, done.  \n' % (
-        self._title,
-        self._done))
-      sys.stderr.flush()
-    else:
-      p = (100 * self._done) / self._total
-      sys.stderr.write('\r%s: %3d%% (%d%s/%d%s), done.  \n' % (
-        self._title,
-        p,
-        self._done, self._units,
-        self._total, self._units))
-      sys.stderr.flush()
+        if self._total <= 0:
+            sys.stderr.write('\r%s: %d, done.  \n' % (
+              self._title,
+              self._done))
+            sys.stderr.flush()
+        else:
+            p = (100 * self._done) / self._total
+            sys.stderr.write('\r%s: %3d%% (%d%s/%d%s), done.  \n' % (
+              self._title,
+              p,
+              self._done, self._units,
+              self._total, self._units))
+            sys.stderr.flush()
diff --git a/project.py b/project.py
index 633ae07..c2d1206 100644
--- a/project.py
+++ b/project.py
@@ -41,2916 +41,2940 @@ from git_refs import GitRefs, HEAD, R_HEADS, R_TAGS, R_PUB, R_M
 
 from pyversion import is_python3
 if is_python3():
-  import urllib.parse
+    import urllib.parse
 else:
-  import imp
-  import urlparse
-  urllib = imp.new_module('urllib')
-  urllib.parse = urlparse
-  # pylint:disable=W0622
-  input = raw_input
-  # pylint:enable=W0622
+    import imp
+    import urlparse
+    urllib = imp.new_module('urllib')
+    urllib.parse = urlparse
+    # pylint:disable=W0622
+    input = raw_input
+    # pylint:enable=W0622
 
 
 def _lwrite(path, content):
-  lock = '%s.lock' % path
+    lock = '%s.lock' % path
 
-  fd = open(lock, 'w')
-  try:
-    fd.write(content)
-  finally:
-    fd.close()
+    fd = open(lock, 'w')
+    try:
+        fd.write(content)
+    finally:
+        fd.close()
 
-  try:
-    os.rename(lock, path)
-  except OSError:
-    os.remove(lock)
-    raise
+    try:
+        os.rename(lock, path)
+    except OSError:
+        os.remove(lock)
+        raise
 
 
 def _error(fmt, *args):
-  msg = fmt % args
-  print('error: %s' % msg, file=sys.stderr)
+    msg = fmt % args
+    print('error: %s' % msg, file=sys.stderr)
 
 
 def _warn(fmt, *args):
-  msg = fmt % args
-  print('warn: %s' % msg, file=sys.stderr)
+    msg = fmt % args
+    print('warn: %s' % msg, file=sys.stderr)
 
 
 def not_rev(r):
-  return '^' + r
+    return '^' + r
 
 
 def sq(r):
-  return "'" + r.replace("'", "'\''") + "'"
+    return "'" + r.replace("'", "'\''") + "'"
 
 _project_hook_list = None
 
 
 def _ProjectHooks():
-  """List the hooks present in the 'hooks' directory.
+    """List the hooks present in the 'hooks' directory.
 
-  These hooks are project hooks and are copied to the '.git/hooks' directory
-  of all subprojects.
+    These hooks are project hooks and are copied to the '.git/hooks' directory
+    of all subprojects.
 
-  This function caches the list of hooks (based on the contents of the
-  'repo/hooks' directory) on the first call.
+    This function caches the list of hooks (based on the contents of the
+    'repo/hooks' directory) on the first call.
 
-  Returns:
-    A list of absolute paths to all of the files in the hooks directory.
-  """
-  global _project_hook_list
-  if _project_hook_list is None:
-    d = os.path.realpath(os.path.abspath(os.path.dirname(__file__)))
-    d = os.path.join(d, 'hooks')
-    _project_hook_list = [os.path.join(d, x) for x in os.listdir(d)]
-  return _project_hook_list
+    Returns:
+      A list of absolute paths to all of the files in the hooks directory.
+    """
+    global _project_hook_list
+    if _project_hook_list is None:
+        d = os.path.realpath(os.path.abspath(os.path.dirname(__file__)))
+        d = os.path.join(d, 'hooks')
+        _project_hook_list = [os.path.join(d, x) for x in os.listdir(d)]
+    return _project_hook_list
 
 
 class DownloadedChange(object):
-  _commit_cache = None
-
-  def __init__(self, project, base, change_id, ps_id, commit):
-    self.project = project
-    self.base = base
-    self.change_id = change_id
-    self.ps_id = ps_id
-    self.commit = commit
-
-  @property
-  def commits(self):
-    if self._commit_cache is None:
-      self._commit_cache = self.project.bare_git.rev_list('--abbrev=8',
-                                                          '--abbrev-commit',
-                                                          '--pretty=oneline',
-                                                          '--reverse',
-                                                          '--date-order',
-                                                          not_rev(self.base),
-                                                          self.commit,
-                                                          '--')
-    return self._commit_cache
+    _commit_cache = None
+
+    def __init__(self, project, base, change_id, ps_id, commit):
+        self.project = project
+        self.base = base
+        self.change_id = change_id
+        self.ps_id = ps_id
+        self.commit = commit
+
+    @property
+    def commits(self):
+        if self._commit_cache is None:
+            self._commit_cache = self.project.bare_git.rev_list('--abbrev=8',
+                                                                '--abbrev-commit',
+                                                                '--pretty=oneline',
+                                                                '--reverse',
+                                                                '--date-order',
+                                                                not_rev(
+                                                                    self.base),
+                                                                self.commit,
+                                                                '--')
+        return self._commit_cache
 
 
 class ReviewableBranch(object):
-  _commit_cache = None
-
-  def __init__(self, project, branch, base):
-    self.project = project
-    self.branch = branch
-    self.base = base
-
-  @property
-  def name(self):
-    return self.branch.name
-
-  @property
-  def commits(self):
-    if self._commit_cache is None:
-      self._commit_cache = self.project.bare_git.rev_list('--abbrev=8',
-                                                          '--abbrev-commit',
-                                                          '--pretty=oneline',
-                                                          '--reverse',
-                                                          '--date-order',
-                                                          not_rev(self.base),
-                                                          R_HEADS + self.name,
-                                                          '--')
-    return self._commit_cache
-
-  @property
-  def unabbrev_commits(self):
-    r = dict()
-    for commit in self.project.bare_git.rev_list(not_rev(self.base),
-                                                 R_HEADS + self.name,
-                                                 '--'):
-      r[commit[0:8]] = commit
-    return r
-
-  @property
-  def date(self):
-    return self.project.bare_git.log('--pretty=format:%cd',
-                                     '-n', '1',
-                                     R_HEADS + self.name,
-                                     '--')
-
-  def UploadForReview(self, people,
-                      auto_topic=False,
-                      draft=False,
-                      dest_branch=None):
-    self.project.UploadForReview(self.name,
-                                 people,
-                                 auto_topic=auto_topic,
-                                 draft=draft,
-                                 dest_branch=dest_branch)
-
-  def GetPublishedRefs(self):
-    refs = {}
-    output = self.project.bare_git.ls_remote(
-        self.branch.remote.SshReviewUrl(self.project.UserEmail),
-        'refs/changes/*')
-    for line in output.split('\n'):
-      try:
-        (sha, ref) = line.split()
-        refs[sha] = ref
-      except ValueError:
-        pass
-
-    return refs
+    _commit_cache = None
+
+    def __init__(self, project, branch, base):
+        self.project = project
+        self.branch = branch
+        self.base = base
+
+    @property
+    def name(self):
+        return self.branch.name
+
+    @property
+    def commits(self):
+        if self._commit_cache is None:
+            self._commit_cache = self.project.bare_git.rev_list('--abbrev=8',
+                                                                '--abbrev-commit',
+                                                                '--pretty=oneline',
+                                                                '--reverse',
+                                                                '--date-order',
+                                                                not_rev(
+                                                                    self.base),
+                                                                R_HEADS + self.name,
+                                                                '--')
+        return self._commit_cache
+
+    @property
+    def unabbrev_commits(self):
+        r = dict()
+        for commit in self.project.bare_git.rev_list(not_rev(self.base),
+                                                     R_HEADS + self.name,
+                                                     '--'):
+            r[commit[0:8]] = commit
+        return r
+
+    @property
+    def date(self):
+        return self.project.bare_git.log('--pretty=format:%cd',
+                                         '-n', '1',
+                                         R_HEADS + self.name,
+                                         '--')
+
+    def UploadForReview(self, people,
+                        auto_topic=False,
+                        draft=False,
+                        dest_branch=None):
+        self.project.UploadForReview(self.name,
+                                     people,
+                                     auto_topic=auto_topic,
+                                     draft=draft,
+                                     dest_branch=dest_branch)
+
+    def GetPublishedRefs(self):
+        refs = {}
+        output = self.project.bare_git.ls_remote(
+            self.branch.remote.SshReviewUrl(self.project.UserEmail),
+            'refs/changes/*')
+        for line in output.split('\n'):
+            try:
+                (sha, ref) = line.split()
+                refs[sha] = ref
+            except ValueError:
+                pass
+
+        return refs
 
 
 class StatusColoring(Coloring):
 
-  def __init__(self, config):
-    Coloring.__init__(self, config, 'status')
-    self.project = self.printer('header', attr='bold')
-    self.branch = self.printer('header', attr='bold')
-    self.nobranch = self.printer('nobranch', fg='red')
-    self.important = self.printer('important', fg='red')
+    def __init__(self, config):
+        Coloring.__init__(self, config, 'status')
+        self.project = self.printer('header', attr='bold')
+        self.branch = self.printer('header', attr='bold')
+        self.nobranch = self.printer('nobranch', fg='red')
+        self.important = self.printer('important', fg='red')
 
-    self.added = self.printer('added', fg='green')
-    self.changed = self.printer('changed', fg='red')
-    self.untracked = self.printer('untracked', fg='red')
+        self.added = self.printer('added', fg='green')
+        self.changed = self.printer('changed', fg='red')
+        self.untracked = self.printer('untracked', fg='red')
 
 
 class DiffColoring(Coloring):
 
-  def __init__(self, config):
-    Coloring.__init__(self, config, 'diff')
-    self.project = self.printer('header', attr='bold')
+    def __init__(self, config):
+        Coloring.__init__(self, config, 'diff')
+        self.project = self.printer('header', attr='bold')
 
 
 class _Annotation(object):
 
-  def __init__(self, name, value, keep):
-    self.name = name
-    self.value = value
-    self.keep = keep
+    def __init__(self, name, value, keep):
+        self.name = name
+        self.value = value
+        self.keep = keep
 
 
 class _CopyFile(object):
 
-  def __init__(self, src, dest, abssrc, absdest):
-    self.src = src
-    self.dest = dest
-    self.abs_src = abssrc
-    self.abs_dest = absdest
-
-  def _Copy(self):
-    src = self.abs_src
-    dest = self.abs_dest
-    # copy file if it does not exist or is out of date
-    if not os.path.exists(dest) or not filecmp.cmp(src, dest):
-      try:
-        # remove existing file first, since it might be read-only
-        if os.path.exists(dest):
-          os.remove(dest)
-        else:
-          dest_dir = os.path.dirname(dest)
-          if not os.path.isdir(dest_dir):
-            os.makedirs(dest_dir)
-        shutil.copy(src, dest)
-        # make the file read-only
-        mode = os.stat(dest)[stat.ST_MODE]
-        mode = mode & ~(stat.S_IWUSR | stat.S_IWGRP | stat.S_IWOTH)
-        os.chmod(dest, mode)
-      except IOError:
-        _error('Cannot copy file %s to %s', src, dest)
+    def __init__(self, src, dest, abssrc, absdest):
+        self.src = src
+        self.dest = dest
+        self.abs_src = abssrc
+        self.abs_dest = absdest
+
+    def _Copy(self):
+        src = self.abs_src
+        dest = self.abs_dest
+        # copy file if it does not exist or is out of date
+        if not os.path.exists(dest) or not filecmp.cmp(src, dest):
+            try:
+                # remove existing file first, since it might be read-only
+                if os.path.exists(dest):
+                    os.remove(dest)
+                else:
+                    dest_dir = os.path.dirname(dest)
+                    if not os.path.isdir(dest_dir):
+                        os.makedirs(dest_dir)
+                shutil.copy(src, dest)
+                # make the file read-only
+                mode = os.stat(dest)[stat.ST_MODE]
+                mode = mode & ~(stat.S_IWUSR | stat.S_IWGRP | stat.S_IWOTH)
+                os.chmod(dest, mode)
+            except IOError:
+                _error('Cannot copy file %s to %s', src, dest)
 
 
 class _LinkFile(object):
 
-  def __init__(self, git_worktree, src, dest, relsrc, absdest):
-    self.git_worktree = git_worktree
-    self.src = src
-    self.dest = dest
-    self.src_rel_to_dest = relsrc
-    self.abs_dest = absdest
-
-  def __linkIt(self, relSrc, absDest):
-    # link file if it does not exist or is out of date
-    if not os.path.islink(absDest) or (os.readlink(absDest) != relSrc):
-      try:
-        # remove existing file first, since it might be read-only
-        if os.path.lexists(absDest):
-          os.remove(absDest)
+    def __init__(self, git_worktree, src, dest, relsrc, absdest):
+        self.git_worktree = git_worktree
+        self.src = src
+        self.dest = dest
+        self.src_rel_to_dest = relsrc
+        self.abs_dest = absdest
+
+    def __linkIt(self, relSrc, absDest):
+        # link file if it does not exist or is out of date
+        if not os.path.islink(absDest) or (os.readlink(absDest) != relSrc):
+            try:
+                # remove existing file first, since it might be read-only
+                if os.path.lexists(absDest):
+                    os.remove(absDest)
+                else:
+                    dest_dir = os.path.dirname(absDest)
+                    if not os.path.isdir(dest_dir):
+                        os.makedirs(dest_dir)
+                os.symlink(relSrc, absDest)
+            except IOError:
+                _error('Cannot link file %s to %s', relSrc, absDest)
+
+    def _Link(self):
+        """Link the self.rel_src_to_dest and self.abs_dest. Handles wild cards
+        on the src linking all of the files in the source in to the destination
+        directory.
+        """
+        # We use the absSrc to handle the situation where the current directory
+        # is not the root of the repo
+        absSrc = os.path.join(self.git_worktree, self.src)
+        if os.path.exists(absSrc):
+            # Entity exists so just a simple one to one link operation
+            self.__linkIt(self.src_rel_to_dest, self.abs_dest)
         else:
-          dest_dir = os.path.dirname(absDest)
-          if not os.path.isdir(dest_dir):
-            os.makedirs(dest_dir)
-        os.symlink(relSrc, absDest)
-      except IOError:
-        _error('Cannot link file %s to %s', relSrc, absDest)
-
-  def _Link(self):
-    """Link the self.rel_src_to_dest and self.abs_dest. Handles wild cards
-    on the src linking all of the files in the source in to the destination
-    directory.
-    """
-    # We use the absSrc to handle the situation where the current directory
-    # is not the root of the repo
-    absSrc = os.path.join(self.git_worktree, self.src)
-    if os.path.exists(absSrc):
-      # Entity exists so just a simple one to one link operation
-      self.__linkIt(self.src_rel_to_dest, self.abs_dest)
-    else:
-      # Entity doesn't exist assume there is a wild card
-      absDestDir = self.abs_dest
-      if os.path.exists(absDestDir) and not os.path.isdir(absDestDir):
-        _error('Link error: src with wildcard, %s must be a directory',
-               absDestDir)
-      else:
-        absSrcFiles = glob.glob(absSrc)
-        for absSrcFile in absSrcFiles:
-          # Create a releative path from source dir to destination dir
-          absSrcDir = os.path.dirname(absSrcFile)
-          relSrcDir = os.path.relpath(absSrcDir, absDestDir)
-
-          # Get the source file name
-          srcFile = os.path.basename(absSrcFile)
-
-          # Now form the final full paths to srcFile. They will be
-          # absolute for the desintaiton and relative for the srouce.
-          absDest = os.path.join(absDestDir, srcFile)
-          relSrc = os.path.join(relSrcDir, srcFile)
-          self.__linkIt(relSrc, absDest)
+            # Entity doesn't exist assume there is a wild card
+            absDestDir = self.abs_dest
+            if os.path.exists(absDestDir) and not os.path.isdir(absDestDir):
+                _error('Link error: src with wildcard, %s must be a directory',
+                       absDestDir)
+            else:
+                absSrcFiles = glob.glob(absSrc)
+                for absSrcFile in absSrcFiles:
+                    # Create a releative path from source dir to destination
+                    # dir
+                    absSrcDir = os.path.dirname(absSrcFile)
+                    relSrcDir = os.path.relpath(absSrcDir, absDestDir)
+
+                    # Get the source file name
+                    srcFile = os.path.basename(absSrcFile)
+
+                    # Now form the final full paths to srcFile. They will be
+                    # absolute for the desintaiton and relative for the srouce.
+                    absDest = os.path.join(absDestDir, srcFile)
+                    relSrc = os.path.join(relSrcDir, srcFile)
+                    self.__linkIt(relSrc, absDest)
 
 
 class RemoteSpec(object):
 
-  def __init__(self,
-               name,
-               url=None,
-               pushUrl=None,
-               review=None,
-               revision=None,
-               orig_name=None):
-    self.name = name
-    self.url = url
-    self.pushUrl = pushUrl
-    self.review = review
-    self.revision = revision
-    self.orig_name = orig_name
+    def __init__(self,
+                 name,
+                 url=None,
+                 pushUrl=None,
+                 review=None,
+                 revision=None,
+                 orig_name=None):
+        self.name = name
+        self.url = url
+        self.pushUrl = pushUrl
+        self.review = review
+        self.revision = revision
+        self.orig_name = orig_name
 
 
 class RepoHook(object):
 
-  """A RepoHook contains information about a script to run as a hook.
-
-  Hooks are used to run a python script before running an upload (for instance,
-  to run presubmit checks).  Eventually, we may have hooks for other actions.
-
-  This shouldn't be confused with files in the 'repo/hooks' directory.  Those
-  files are copied into each '.git/hooks' folder for each project.  Repo-level
-  hooks are associated instead with repo actions.
-
-  Hooks are always python.  When a hook is run, we will load the hook into the
-  interpreter and execute its main() function.
-  """
-
-  def __init__(self,
-               hook_type,
-               hooks_project,
-               topdir,
-               manifest_url,
-               abort_if_user_denies=False):
-    """RepoHook constructor.
-
-    Params:
-      hook_type: A string representing the type of hook.  This is also used
-          to figure out the name of the file containing the hook.  For
-          example: 'pre-upload'.
-      hooks_project: The project containing the repo hooks.  If you have a
-          manifest, this is manifest.repo_hooks_project.  OK if this is None,
-          which will make the hook a no-op.
-      topdir: Repo's top directory (the one containing the .repo directory).
-          Scripts will run with CWD as this directory.  If you have a manifest,
-          this is manifest.topdir
-      manifest_url: The URL to the manifest git repo.
-      abort_if_user_denies: If True, we'll throw a HookError() if the user
-          doesn't allow us to run the hook.
-    """
-    self._hook_type = hook_type
-    self._hooks_project = hooks_project
-    self._manifest_url = manifest_url
-    self._topdir = topdir
-    self._abort_if_user_denies = abort_if_user_denies
-
-    # Store the full path to the script for convenience.
-    if self._hooks_project:
-      self._script_fullpath = os.path.join(self._hooks_project.worktree,
-                                           self._hook_type + '.py')
-    else:
-      self._script_fullpath = None
-
-  def _GetHash(self):
-    """Return a hash of the contents of the hooks directory.
-
-    We'll just use git to do this.  This hash has the property that if anything
-    changes in the directory we will return a different has.
-
-    SECURITY CONSIDERATION:
-      This hash only represents the contents of files in the hook directory, not
-      any other files imported or called by hooks.  Changes to imported files
-      can change the script behavior without affecting the hash.
+    """A RepoHook contains information about a script to run as a hook.
 
-    Returns:
-      A string representing the hash.  This will always be ASCII so that it can
-      be printed to the user easily.
-    """
-    assert self._hooks_project, "Must have hooks to calculate their hash."
-
-    # We will use the work_git object rather than just calling GetRevisionId().
-    # That gives us a hash of the latest checked in version of the files that
-    # the user will actually be executing.  Specifically, GetRevisionId()
-    # doesn't appear to change even if a user checks out a different version
-    # of the hooks repo (via git checkout) nor if a user commits their own revs.
-    #
-    # NOTE: Local (non-committed) changes will not be factored into this hash.
-    # I think this is OK, since we're really only worried about warning the user
-    # about upstream changes.
-    return self._hooks_project.work_git.rev_parse('HEAD')
-
-  def _GetMustVerb(self):
-    """Return 'must' if the hook is required; 'should' if not."""
-    if self._abort_if_user_denies:
-      return 'must'
-    else:
-      return 'should'
-
-  def _CheckForHookApproval(self):
-    """Check to see whether this hook has been approved.
-
-    We'll accept approval of manifest URLs if they're using secure transports.
-    This way the user can say they trust the manifest hoster.  For insecure
-    hosts, we fall back to checking the hash of the hooks repo.
-
-    Note that we ask permission for each individual hook even though we use
-    the hash of all hooks when detecting changes.  We'd like the user to be
-    able to approve / deny each hook individually.  We only use the hash of all
-    hooks because there is no other easy way to detect changes to local imports.
+    Hooks are used to run a python script before running an upload (for instance,
+    to run presubmit checks).  Eventually, we may have hooks for other actions.
 
-    Returns:
-      True if this hook is approved to run; False otherwise.
+    This shouldn't be confused with files in the 'repo/hooks' directory.  Those
+    files are copied into each '.git/hooks' folder for each project.  Repo-level
+    hooks are associated instead with repo actions.
 
-    Raises:
-      HookError: Raised if the user doesn't approve and abort_if_user_denies
-          was passed to the consturctor.
+    Hooks are always python.  When a hook is run, we will load the hook into the
+    interpreter and execute its main() function.
     """
-    if self._ManifestUrlHasSecureScheme():
-      return self._CheckForHookApprovalManifest()
-    else:
-      return self._CheckForHookApprovalHash()
-
-  def _CheckForHookApprovalHelper(self, subkey, new_val, main_prompt,
-                                  changed_prompt):
-    """Check for approval for a particular attribute and hook.
-
-    Args:
-      subkey: The git config key under [repo.hooks.<hook_type>] to store the
-          last approved string.
-      new_val: The new value to compare against the last approved one.
-      main_prompt: Message to display to the user to ask for approval.
-      changed_prompt: Message explaining why we're re-asking for approval.
 
-    Returns:
-      True if this hook is approved to run; False otherwise.
+    def __init__(self,
+                 hook_type,
+                 hooks_project,
+                 topdir,
+                 manifest_url,
+                 abort_if_user_denies=False):
+        """RepoHook constructor.
+
+        Params:
+          hook_type: A string representing the type of hook.  This is also used
+              to figure out the name of the file containing the hook.  For
+              example: 'pre-upload'.
+          hooks_project: The project containing the repo hooks.  If you have a
+              manifest, this is manifest.repo_hooks_project.  OK if this is None,
+              which will make the hook a no-op.
+          topdir: Repo's top directory (the one containing the .repo directory).
+              Scripts will run with CWD as this directory.  If you have a manifest,
+              this is manifest.topdir
+          manifest_url: The URL to the manifest git repo.
+          abort_if_user_denies: If True, we'll throw a HookError() if the user
+              doesn't allow us to run the hook.
+        """
+        self._hook_type = hook_type
+        self._hooks_project = hooks_project
+        self._manifest_url = manifest_url
+        self._topdir = topdir
+        self._abort_if_user_denies = abort_if_user_denies
+
+        # Store the full path to the script for convenience.
+        if self._hooks_project:
+            self._script_fullpath = os.path.join(self._hooks_project.worktree,
+                                                 self._hook_type + '.py')
+        else:
+            self._script_fullpath = None
 
-    Raises:
-      HookError: Raised if the user doesn't approve and abort_if_user_denies
-          was passed to the consturctor.
-    """
-    hooks_config = self._hooks_project.config
-    git_approval_key = 'repo.hooks.%s.%s' % (self._hook_type, subkey)
+    def _GetHash(self):
+        """Return a hash of the contents of the hooks directory.
 
-    # Get the last value that the user approved for this hook; may be None.
-    old_val = hooks_config.GetString(git_approval_key)
+        We'll just use git to do this.  This hash has the property that if anything
+        changes in the directory we will return a different has.
 
-    if old_val is not None:
-      # User previously approved hook and asked not to be prompted again.
-      if new_val == old_val:
-        # Approval matched.  We're done.
-        return True
-      else:
-        # Give the user a reason why we're prompting, since they last told
-        # us to "never ask again".
-        prompt = 'WARNING: %s\n\n' % (changed_prompt,)
-    else:
-      prompt = ''
-
-    # Prompt the user if we're not on a tty; on a tty we'll assume "no".
-    if sys.stdout.isatty():
-      prompt += main_prompt + ' (yes/always/NO)? '
-      response = input(prompt).lower()
-      print()
-
-      # User is doing a one-time approval.
-      if response in ('y', 'yes'):
-        return True
-      elif response == 'always':
-        hooks_config.SetString(git_approval_key, new_val)
-        return True
+        SECURITY CONSIDERATION:
+          This hash only represents the contents of files in the hook directory, not
+          any other files imported or called by hooks.  Changes to imported files
+          can change the script behavior without affecting the hash.
 
-    # For anything else, we'll assume no approval.
-    if self._abort_if_user_denies:
-      raise HookError('You must allow the %s hook or use --no-verify.' %
-                      self._hook_type)
+        Returns:
+          A string representing the hash.  This will always be ASCII so that it can
+          be printed to the user easily.
+        """
+        assert self._hooks_project, "Must have hooks to calculate their hash."
+
+        # We will use the work_git object rather than just calling GetRevisionId().
+        # That gives us a hash of the latest checked in version of the files that
+        # the user will actually be executing.  Specifically, GetRevisionId()
+        # doesn't appear to change even if a user checks out a different version
+        # of the hooks repo (via git checkout) nor if a user commits their own revs.
+        #
+        # NOTE: Local (non-committed) changes will not be factored into this hash.
+        # I think this is OK, since we're really only worried about warning the user
+        # about upstream changes.
+        return self._hooks_project.work_git.rev_parse('HEAD')
+
+    def _GetMustVerb(self):
+        """Return 'must' if the hook is required; 'should' if not."""
+        if self._abort_if_user_denies:
+            return 'must'
+        else:
+            return 'should'
 
-    return False
+    def _CheckForHookApproval(self):
+        """Check to see whether this hook has been approved.
 
-  def _ManifestUrlHasSecureScheme(self):
-    """Check if the URI for the manifest is a secure transport."""
-    secure_schemes = ('file', 'https', 'ssh', 'persistent-https', 'sso', 'rpc')
-    parse_results = urllib.parse.urlparse(self._manifest_url)
-    return parse_results.scheme in secure_schemes
+        We'll accept approval of manifest URLs if they're using secure transports.
+        This way the user can say they trust the manifest hoster.  For insecure
+        hosts, we fall back to checking the hash of the hooks repo.
 
-  def _CheckForHookApprovalManifest(self):
-    """Check whether the user has approved this manifest host.
+        Note that we ask permission for each individual hook even though we use
+        the hash of all hooks when detecting changes.  We'd like the user to be
+        able to approve / deny each hook individually.  We only use the hash of all
+        hooks because there is no other easy way to detect changes to local imports.
 
-    Returns:
-      True if this hook is approved to run; False otherwise.
-    """
-    return self._CheckForHookApprovalHelper(
-        'approvedmanifest',
-        self._manifest_url,
-        'Run hook scripts from %s' % (self._manifest_url,),
-        'Manifest URL has changed since %s was allowed.' % (self._hook_type,))
+        Returns:
+          True if this hook is approved to run; False otherwise.
+
+        Raises:
+          HookError: Raised if the user doesn't approve and abort_if_user_denies
+              was passed to the consturctor.
+        """
+        if self._ManifestUrlHasSecureScheme():
+            return self._CheckForHookApprovalManifest()
+        else:
+            return self._CheckForHookApprovalHash()
 
-  def _CheckForHookApprovalHash(self):
-    """Check whether the user has approved the hooks repo.
+    def _CheckForHookApprovalHelper(self, subkey, new_val, main_prompt,
+                                    changed_prompt):
+        """Check for approval for a particular attribute and hook.
 
-    Returns:
-      True if this hook is approved to run; False otherwise.
-    """
-    prompt = ('Repo %s run the script:\n'
-              '  %s\n'
-              '\n'
-              'Do you want to allow this script to run')
-    return self._CheckForHookApprovalHelper(
-        'approvedhash',
-        self._GetHash(),
-        prompt % (self._GetMustVerb(), self._script_fullpath),
-        'Scripts have changed since %s was allowed.' % (self._hook_type,))
-
-  def _ExecuteHook(self, **kwargs):
-    """Actually execute the given hook.
-
-    This will run the hook's 'main' function in our python interpreter.
-
-    Args:
-      kwargs: Keyword arguments to pass to the hook.  These are often specific
-          to the hook type.  For instance, pre-upload hooks will contain
-          a project_list.
-    """
-    # Keep sys.path and CWD stashed away so that we can always restore them
-    # upon function exit.
-    orig_path = os.getcwd()
-    orig_syspath = sys.path
+        Args:
+          subkey: The git config key under [repo.hooks.<hook_type>] to store the
+              last approved string.
+          new_val: The new value to compare against the last approved one.
+          main_prompt: Message to display to the user to ask for approval.
+          changed_prompt: Message explaining why we're re-asking for approval.
 
-    try:
-      # Always run hooks with CWD as topdir.
-      os.chdir(self._topdir)
-
-      # Put the hook dir as the first item of sys.path so hooks can do
-      # relative imports.  We want to replace the repo dir as [0] so
-      # hooks can't import repo files.
-      sys.path = [os.path.dirname(self._script_fullpath)] + sys.path[1:]
-
-      # Exec, storing global context in the context dict.  We catch exceptions
-      # and  convert to a HookError w/ just the failing traceback.
-      context = {'__file__': self._script_fullpath}
-      try:
-        exec(compile(open(self._script_fullpath).read(),
-                     self._script_fullpath, 'exec'), context)
-      except Exception:
-        raise HookError('%s\nFailed to import %s hook; see traceback above.' %
-                        (traceback.format_exc(), self._hook_type))
-
-      # Running the script should have defined a main() function.
-      if 'main' not in context:
-        raise HookError('Missing main() in: "%s"' % self._script_fullpath)
-
-      # Add 'hook_should_take_kwargs' to the arguments to be passed to main.
-      # We don't actually want hooks to define their main with this argument--
-      # it's there to remind them that their hook should always take **kwargs.
-      # For instance, a pre-upload hook should be defined like:
-      #   def main(project_list, **kwargs):
-      #
-      # This allows us to later expand the API without breaking old hooks.
-      kwargs = kwargs.copy()
-      kwargs['hook_should_take_kwargs'] = True
-
-      # Call the main function in the hook.  If the hook should cause the
-      # build to fail, it will raise an Exception.  We'll catch that convert
-      # to a HookError w/ just the failing traceback.
-      try:
-        context['main'](**kwargs)
-      except Exception:
-        raise HookError('%s\nFailed to run main() for %s hook; see traceback '
-                        'above.' % (traceback.format_exc(),
-                                    self._hook_type))
-    finally:
-      # Restore sys.path and CWD.
-      sys.path = orig_syspath
-      os.chdir(orig_path)
-
-  def Run(self, user_allows_all_hooks, **kwargs):
-    """Run the hook.
-
-    If the hook doesn't exist (because there is no hooks project or because
-    this particular hook is not enabled), this is a no-op.
-
-    Args:
-      user_allows_all_hooks: If True, we will never prompt about running the
-          hook--we'll just assume it's OK to run it.
-      kwargs: Keyword arguments to pass to the hook.  These are often specific
-          to the hook type.  For instance, pre-upload hooks will contain
-          a project_list.
-
-    Raises:
-      HookError: If there was a problem finding the hook or the user declined
-          to run a required hook (from _CheckForHookApproval).
-    """
-    # No-op if there is no hooks project or if hook is disabled.
-    if ((not self._hooks_project) or (self._hook_type not in
-                                      self._hooks_project.enabled_repo_hooks)):
-      return
+        Returns:
+          True if this hook is approved to run; False otherwise.
+
+        Raises:
+          HookError: Raised if the user doesn't approve and abort_if_user_denies
+              was passed to the consturctor.
+        """
+        hooks_config = self._hooks_project.config
+        git_approval_key = 'repo.hooks.%s.%s' % (self._hook_type, subkey)
+
+        # Get the last value that the user approved for this hook; may be None.
+        old_val = hooks_config.GetString(git_approval_key)
+
+        if old_val is not None:
+            # User previously approved hook and asked not to be prompted again.
+            if new_val == old_val:
+                # Approval matched.  We're done.
+                return True
+            else:
+                # Give the user a reason why we're prompting, since they last told
+                # us to "never ask again".
+                prompt = 'WARNING: %s\n\n' % (changed_prompt,)
+        else:
+            prompt = ''
+
+        # Prompt the user if we're not on a tty; on a tty we'll assume "no".
+        if sys.stdout.isatty():
+            prompt += main_prompt + ' (yes/always/NO)? '
+            response = input(prompt).lower()
+            print()
+
+            # User is doing a one-time approval.
+            if response in ('y', 'yes'):
+                return True
+            elif response == 'always':
+                hooks_config.SetString(git_approval_key, new_val)
+                return True
+
+        # For anything else, we'll assume no approval.
+        if self._abort_if_user_denies:
+            raise HookError('You must allow the %s hook or use --no-verify.' %
+                            self._hook_type)
+
+        return False
+
+    def _ManifestUrlHasSecureScheme(self):
+        """Check if the URI for the manifest is a secure transport."""
+        secure_schemes = ('file', 'https', 'ssh',
+                          'persistent-https', 'sso', 'rpc')
+        parse_results = urllib.parse.urlparse(self._manifest_url)
+        return parse_results.scheme in secure_schemes
 
-    # Bail with a nice error if we can't find the hook.
-    if not os.path.isfile(self._script_fullpath):
-      raise HookError('Couldn\'t find repo hook: "%s"' % self._script_fullpath)
+    def _CheckForHookApprovalManifest(self):
+        """Check whether the user has approved this manifest host.
 
-    # Make sure the user is OK with running the hook.
-    if (not user_allows_all_hooks) and (not self._CheckForHookApproval()):
-      return
+        Returns:
+          True if this hook is approved to run; False otherwise.
+        """
+        return self._CheckForHookApprovalHelper(
+            'approvedmanifest',
+            self._manifest_url,
+            'Run hook scripts from %s' % (self._manifest_url,),
+            'Manifest URL has changed since %s was allowed.' % (self._hook_type,))
 
-    # Run the hook with the same version of python we're using.
-    self._ExecuteHook(**kwargs)
+    def _CheckForHookApprovalHash(self):
+        """Check whether the user has approved the hooks repo.
+
+        Returns:
+          True if this hook is approved to run; False otherwise.
+        """
+        prompt = ('Repo %s run the script:\n'
+                  '  %s\n'
+                  '\n'
+                  'Do you want to allow this script to run')
+        return self._CheckForHookApprovalHelper(
+            'approvedhash',
+            self._GetHash(),
+            prompt % (self._GetMustVerb(), self._script_fullpath),
+            'Scripts have changed since %s was allowed.' % (self._hook_type,))
+
+    def _ExecuteHook(self, **kwargs):
+        """Actually execute the given hook.
+
+        This will run the hook's 'main' function in our python interpreter.
+
+        Args:
+          kwargs: Keyword arguments to pass to the hook.  These are often specific
+              to the hook type.  For instance, pre-upload hooks will contain
+              a project_list.
+        """
+        # Keep sys.path and CWD stashed away so that we can always restore them
+        # upon function exit.
+        orig_path = os.getcwd()
+        orig_syspath = sys.path
+
+        try:
+            # Always run hooks with CWD as topdir.
+            os.chdir(self._topdir)
+
+            # Put the hook dir as the first item of sys.path so hooks can do
+            # relative imports.  We want to replace the repo dir as [0] so
+            # hooks can't import repo files.
+            sys.path = [os.path.dirname(self._script_fullpath)] + sys.path[1:]
+
+            # Exec, storing global context in the context dict.  We catch exceptions
+            # and  convert to a HookError w/ just the failing traceback.
+            context = {'__file__': self._script_fullpath}
+            try:
+                exec(compile(open(self._script_fullpath).read(),
+                             self._script_fullpath, 'exec'), context)
+            except Exception:
+                raise HookError('%s\nFailed to import %s hook; see traceback above.' %
+                                (traceback.format_exc(), self._hook_type))
+
+            # Running the script should have defined a main() function.
+            if 'main' not in context:
+                raise HookError('Missing main() in: "%s"' %
+                                self._script_fullpath)
+
+            # Add 'hook_should_take_kwargs' to the arguments to be passed to main.
+            # We don't actually want hooks to define their main with this argument--
+            # it's there to remind them that their hook should always take **kwargs.
+            # For instance, a pre-upload hook should be defined like:
+            #   def main(project_list, **kwargs):
+            #
+            # This allows us to later expand the API without breaking old
+            # hooks.
+            kwargs = kwargs.copy()
+            kwargs['hook_should_take_kwargs'] = True
+
+            # Call the main function in the hook.  If the hook should cause the
+            # build to fail, it will raise an Exception.  We'll catch that convert
+            # to a HookError w/ just the failing traceback.
+            try:
+                context['main'](**kwargs)
+            except Exception:
+                raise HookError('%s\nFailed to run main() for %s hook; see traceback '
+                                'above.' % (traceback.format_exc(),
+                                            self._hook_type))
+        finally:
+            # Restore sys.path and CWD.
+            sys.path = orig_syspath
+            os.chdir(orig_path)
+
+    def Run(self, user_allows_all_hooks, **kwargs):
+        """Run the hook.
+
+        If the hook doesn't exist (because there is no hooks project or because
+        this particular hook is not enabled), this is a no-op.
+
+        Args:
+          user_allows_all_hooks: If True, we will never prompt about running the
+              hook--we'll just assume it's OK to run it.
+          kwargs: Keyword arguments to pass to the hook.  These are often specific
+              to the hook type.  For instance, pre-upload hooks will contain
+              a project_list.
+
+        Raises:
+          HookError: If there was a problem finding the hook or the user declined
+              to run a required hook (from _CheckForHookApproval).
+        """
+        # No-op if there is no hooks project or if hook is disabled.
+        if ((not self._hooks_project) or (self._hook_type not in
+                                          self._hooks_project.enabled_repo_hooks)):
+            return
+
+        # Bail with a nice error if we can't find the hook.
+        if not os.path.isfile(self._script_fullpath):
+            raise HookError('Couldn\'t find repo hook: "%s"' %
+                            self._script_fullpath)
+
+        # Make sure the user is OK with running the hook.
+        if (not user_allows_all_hooks) and (not self._CheckForHookApproval()):
+            return
+
+        # Run the hook with the same version of python we're using.
+        self._ExecuteHook(**kwargs)
 
 
 class Project(object):
-  # These objects can be shared between several working trees.
-  shareable_files = ['description', 'info']
-  shareable_dirs = ['hooks', 'objects', 'rr-cache', 'svn']
-  # These objects can only be used by a single working tree.
-  working_tree_files = ['config', 'packed-refs', 'shallow']
-  working_tree_dirs = ['logs', 'refs']
-
-  def __init__(self,
-               manifest,
-               name,
-               remote,
-               gitdir,
-               objdir,
-               worktree,
-               relpath,
-               revisionExpr,
-               revisionId,
-               rebase=True,
-               groups=None,
-               sync_c=False,
-               sync_s=False,
-               clone_depth=None,
-               upstream=None,
-               parent=None,
-               is_derived=False,
-               dest_branch=None,
-               optimized_fetch=False,
-               old_revision=None):
-    """Init a Project object.
-
-    Args:
-      manifest: The XmlManifest object.
-      name: The `name` attribute of manifest.xml's project element.
-      remote: RemoteSpec object specifying its remote's properties.
-      gitdir: Absolute path of git directory.
-      objdir: Absolute path of directory to store git objects.
-      worktree: Absolute path of git working tree.
-      relpath: Relative path of git working tree to repo's top directory.
-      revisionExpr: The `revision` attribute of manifest.xml's project element.
-      revisionId: git commit id for checking out.
-      rebase: The `rebase` attribute of manifest.xml's project element.
-      groups: The `groups` attribute of manifest.xml's project element.
-      sync_c: The `sync-c` attribute of manifest.xml's project element.
-      sync_s: The `sync-s` attribute of manifest.xml's project element.
-      upstream: The `upstream` attribute of manifest.xml's project element.
-      parent: The parent Project object.
-      is_derived: False if the project was explicitly defined in the manifest;
-                  True if the project is a discovered submodule.
-      dest_branch: The branch to which to push changes for review by default.
-      optimized_fetch: If True, when a project is set to a sha1 revision, only
-                       fetch from the remote if the sha1 is not present locally.
-      old_revision: saved git commit id for open GITC projects.
-    """
-    self.manifest = manifest
-    self.name = name
-    self.remote = remote
-    self.gitdir = gitdir.replace('\\', '/')
-    self.objdir = objdir.replace('\\', '/')
-    if worktree:
-      self.worktree = os.path.normpath(worktree.replace('\\', '/'))
-    else:
-      self.worktree = None
-    self.relpath = relpath
-    self.revisionExpr = revisionExpr
-
-    if revisionId is None \
-            and revisionExpr \
-            and IsId(revisionExpr):
-      self.revisionId = revisionExpr
-    else:
-      self.revisionId = revisionId
-
-    self.rebase = rebase
-    self.groups = groups
-    self.sync_c = sync_c
-    self.sync_s = sync_s
-    self.clone_depth = clone_depth
-    self.upstream = upstream
-    self.parent = parent
-    self.is_derived = is_derived
-    self.optimized_fetch = optimized_fetch
-    self.subprojects = []
-
-    self.snapshots = {}
-    self.copyfiles = []
-    self.linkfiles = []
-    self.annotations = []
-    self.config = GitConfig.ForRepository(gitdir=self.gitdir,
-                                          defaults=self.manifest.globalConfig)
-
-    if self.worktree:
-      self.work_git = self._GitGetByExec(self, bare=False, gitdir=gitdir)
-    else:
-      self.work_git = None
-    self.bare_git = self._GitGetByExec(self, bare=True, gitdir=gitdir)
-    self.bare_ref = GitRefs(gitdir)
-    self.bare_objdir = self._GitGetByExec(self, bare=True, gitdir=objdir)
-    self.dest_branch = dest_branch
-    self.old_revision = old_revision
-
-    # This will be filled in if a project is later identified to be the
-    # project containing repo hooks.
-    self.enabled_repo_hooks = []
-
-  @property
-  def Derived(self):
-    return self.is_derived
-
-  @property
-  def Exists(self):
-    return os.path.isdir(self.gitdir) and os.path.isdir(self.objdir)
-
-  @property
-  def CurrentBranch(self):
-    """Obtain the name of the currently checked out branch.
-       The branch name omits the 'refs/heads/' prefix.
-       None is returned if the project is on a detached HEAD.
-    """
-    b = self.work_git.GetHead()
-    if b.startswith(R_HEADS):
-      return b[len(R_HEADS):]
-    return None
-
-  def IsRebaseInProgress(self):
-    w = self.worktree
-    g = os.path.join(w, '.git')
-    return os.path.exists(os.path.join(g, 'rebase-apply')) \
-        or os.path.exists(os.path.join(g, 'rebase-merge')) \
-        or os.path.exists(os.path.join(w, '.dotest'))
-
-  def IsDirty(self, consider_untracked=True):
-    """Is the working directory modified in some way?
-    """
-    self.work_git.update_index('-q',
-                               '--unmerged',
-                               '--ignore-missing',
-                               '--refresh')
-    if self.work_git.DiffZ('diff-index', '-M', '--cached', HEAD):
-      return True
-    if self.work_git.DiffZ('diff-files'):
-      return True
-    if consider_untracked and self.work_git.LsOthers():
-      return True
-    return False
-
-  _userident_name = None
-  _userident_email = None
-
-  @property
-  def UserName(self):
-    """Obtain the user's personal name.
-    """
-    if self._userident_name is None:
-      self._LoadUserIdentity()
-    return self._userident_name
-
-  @property
-  def UserEmail(self):
-    """Obtain the user's email address.  This is very likely
-       to be their Gerrit login.
-    """
-    if self._userident_email is None:
-      self._LoadUserIdentity()
-    return self._userident_email
-
-  def _LoadUserIdentity(self):
-    u = self.bare_git.var('GIT_COMMITTER_IDENT')
-    m = re.compile("^(.*) <([^>]*)> ").match(u)
-    if m:
-      self._userident_name = m.group(1)
-      self._userident_email = m.group(2)
-    else:
-      self._userident_name = ''
-      self._userident_email = ''
-
-  def GetRemote(self, name):
-    """Get the configuration for a single remote.
-    """
-    return self.config.GetRemote(name)
+    # These objects can be shared between several working trees.
+    shareable_files = ['description', 'info']
+    shareable_dirs = ['hooks', 'objects', 'rr-cache', 'svn']
+    # These objects can only be used by a single working tree.
+    working_tree_files = ['config', 'packed-refs', 'shallow']
+    working_tree_dirs = ['logs', 'refs']
+
+    def __init__(self,
+                 manifest,
+                 name,
+                 remote,
+                 gitdir,
+                 objdir,
+                 worktree,
+                 relpath,
+                 revisionExpr,
+                 revisionId,
+                 rebase=True,
+                 groups=None,
+                 sync_c=False,
+                 sync_s=False,
+                 clone_depth=None,
+                 upstream=None,
+                 parent=None,
+                 is_derived=False,
+                 dest_branch=None,
+                 optimized_fetch=False,
+                 old_revision=None):
+        """Init a Project object.
 
-  def GetBranch(self, name):
-    """Get the configuration for a single branch.
-    """
-    return self.config.GetBranch(name)
+        Args:
+          manifest: The XmlManifest object.
+          name: The `name` attribute of manifest.xml's project element.
+          remote: RemoteSpec object specifying its remote's properties.
+          gitdir: Absolute path of git directory.
+          objdir: Absolute path of directory to store git objects.
+          worktree: Absolute path of git working tree.
+          relpath: Relative path of git working tree to repo's top directory.
+          revisionExpr: The `revision` attribute of manifest.xml's project element.
+          revisionId: git commit id for checking out.
+          rebase: The `rebase` attribute of manifest.xml's project element.
+          groups: The `groups` attribute of manifest.xml's project element.
+          sync_c: The `sync-c` attribute of manifest.xml's project element.
+          sync_s: The `sync-s` attribute of manifest.xml's project element.
+          upstream: The `upstream` attribute of manifest.xml's project element.
+          parent: The parent Project object.
+          is_derived: False if the project was explicitly defined in the manifest;
+                      True if the project is a discovered submodule.
+          dest_branch: The branch to which to push changes for review by default.
+          optimized_fetch: If True, when a project is set to a sha1 revision, only
+                           fetch from the remote if the sha1 is not present locally.
+          old_revision: saved git commit id for open GITC projects.
+        """
+        self.manifest = manifest
+        self.name = name
+        self.remote = remote
+        self.gitdir = gitdir.replace('\\', '/')
+        self.objdir = objdir.replace('\\', '/')
+        if worktree:
+            self.worktree = os.path.normpath(worktree.replace('\\', '/'))
+        else:
+            self.worktree = None
+        self.relpath = relpath
+        self.revisionExpr = revisionExpr
+
+        if revisionId is None \
+                and revisionExpr \
+                and IsId(revisionExpr):
+            self.revisionId = revisionExpr
+        else:
+            self.revisionId = revisionId
+
+        self.rebase = rebase
+        self.groups = groups
+        self.sync_c = sync_c
+        self.sync_s = sync_s
+        self.clone_depth = clone_depth
+        self.upstream = upstream
+        self.parent = parent
+        self.is_derived = is_derived
+        self.optimized_fetch = optimized_fetch
+        self.subprojects = []
+
+        self.snapshots = {}
+        self.copyfiles = []
+        self.linkfiles = []
+        self.annotations = []
+        self.config = GitConfig.ForRepository(gitdir=self.gitdir,
+                                              defaults=self.manifest.globalConfig)
+
+        if self.worktree:
+            self.work_git = self._GitGetByExec(self, bare=False, gitdir=gitdir)
+        else:
+            self.work_git = None
+        self.bare_git = self._GitGetByExec(self, bare=True, gitdir=gitdir)
+        self.bare_ref = GitRefs(gitdir)
+        self.bare_objdir = self._GitGetByExec(self, bare=True, gitdir=objdir)
+        self.dest_branch = dest_branch
+        self.old_revision = old_revision
+
+        # This will be filled in if a project is later identified to be the
+        # project containing repo hooks.
+        self.enabled_repo_hooks = []
+
+    @property
+    def Derived(self):
+        return self.is_derived
+
+    @property
+    def Exists(self):
+        return os.path.isdir(self.gitdir) and os.path.isdir(self.objdir)
+
+    @property
+    def CurrentBranch(self):
+        """Obtain the name of the currently checked out branch.
+           The branch name omits the 'refs/heads/' prefix.
+           None is returned if the project is on a detached HEAD.
+        """
+        b = self.work_git.GetHead()
+        if b.startswith(R_HEADS):
+            return b[len(R_HEADS):]
+        return None
+
+    def IsRebaseInProgress(self):
+        w = self.worktree
+        g = os.path.join(w, '.git')
+        return os.path.exists(os.path.join(g, 'rebase-apply')) \
+            or os.path.exists(os.path.join(g, 'rebase-merge')) \
+            or os.path.exists(os.path.join(w, '.dotest'))
+
+    def IsDirty(self, consider_untracked=True):
+        """Is the working directory modified in some way?
+        """
+        self.work_git.update_index('-q',
+                                   '--unmerged',
+                                   '--ignore-missing',
+                                   '--refresh')
+        if self.work_git.DiffZ('diff-index', '-M', '--cached', HEAD):
+            return True
+        if self.work_git.DiffZ('diff-files'):
+            return True
+        if consider_untracked and self.work_git.LsOthers():
+            return True
+        return False
+
+    _userident_name = None
+    _userident_email = None
+
+    @property
+    def UserName(self):
+        """Obtain the user's personal name.
+        """
+        if self._userident_name is None:
+            self._LoadUserIdentity()
+        return self._userident_name
+
+    @property
+    def UserEmail(self):
+        """Obtain the user's email address.  This is very likely
+           to be their Gerrit login.
+        """
+        if self._userident_email is None:
+            self._LoadUserIdentity()
+        return self._userident_email
+
+    def _LoadUserIdentity(self):
+        u = self.bare_git.var('GIT_COMMITTER_IDENT')
+        m = re.compile("^(.*) <([^>]*)> ").match(u)
+        if m:
+            self._userident_name = m.group(1)
+            self._userident_email = m.group(2)
+        else:
+            self._userident_name = ''
+            self._userident_email = ''
+
+    def GetRemote(self, name):
+        """Get the configuration for a single remote.
+        """
+        return self.config.GetRemote(name)
+
+    def GetBranch(self, name):
+        """Get the configuration for a single branch.
+        """
+        return self.config.GetBranch(name)
+
+    def GetBranches(self):
+        """Get all existing local branches.
+        """
+        current = self.CurrentBranch
+        all_refs = self._allrefs
+        heads = {}
+
+        for name, ref_id in all_refs.items():
+            if name.startswith(R_HEADS):
+                name = name[len(R_HEADS):]
+                b = self.GetBranch(name)
+                b.current = name == current
+                b.published = None
+                b.revision = ref_id
+                heads[name] = b
+
+        for name, ref_id in all_refs.items():
+            if name.startswith(R_PUB):
+                name = name[len(R_PUB):]
+                b = heads.get(name)
+                if b:
+                    b.published = ref_id
+
+        return heads
+
+    def MatchesGroups(self, manifest_groups):
+        """Returns true if the manifest groups specified at init should cause
+           this project to be synced.
+           Prefixing a manifest group with "-" inverts the meaning of a group.
+           All projects are implicitly labelled with "all".
+
+           labels are resolved in order.  In the example case of
+           project_groups: "all,group1,group2"
+           manifest_groups: "-group1,group2"
+           the project will be matched.
+
+           The special manifest group "default" will match any project that
+           does not have the special project group "notdefault"
+        """
+        expanded_manifest_groups = manifest_groups or ['default']
+        expanded_project_groups = ['all'] + (self.groups or [])
+        if 'notdefault' not in expanded_project_groups:
+            expanded_project_groups += ['default']
 
-  def GetBranches(self):
-    """Get all existing local branches.
-    """
-    current = self.CurrentBranch
-    all_refs = self._allrefs
-    heads = {}
-
-    for name, ref_id in all_refs.items():
-      if name.startswith(R_HEADS):
-        name = name[len(R_HEADS):]
-        b = self.GetBranch(name)
-        b.current = name == current
-        b.published = None
-        b.revision = ref_id
-        heads[name] = b
-
-    for name, ref_id in all_refs.items():
-      if name.startswith(R_PUB):
-        name = name[len(R_PUB):]
-        b = heads.get(name)
-        if b:
-          b.published = ref_id
-
-    return heads
-
-  def MatchesGroups(self, manifest_groups):
-    """Returns true if the manifest groups specified at init should cause
-       this project to be synced.
-       Prefixing a manifest group with "-" inverts the meaning of a group.
-       All projects are implicitly labelled with "all".
-
-       labels are resolved in order.  In the example case of
-       project_groups: "all,group1,group2"
-       manifest_groups: "-group1,group2"
-       the project will be matched.
-
-       The special manifest group "default" will match any project that
-       does not have the special project group "notdefault"
-    """
-    expanded_manifest_groups = manifest_groups or ['default']
-    expanded_project_groups = ['all'] + (self.groups or [])
-    if 'notdefault' not in expanded_project_groups:
-      expanded_project_groups += ['default']
-
-    matched = False
-    for group in expanded_manifest_groups:
-      if group.startswith('-') and group[1:] in expanded_project_groups:
         matched = False
-      elif group in expanded_project_groups:
-        matched = True
+        for group in expanded_manifest_groups:
+            if group.startswith('-') and group[1:] in expanded_project_groups:
+                matched = False
+            elif group in expanded_project_groups:
+                matched = True
 
-    return matched
+        return matched
 
 # Status Display ##
-  def UncommitedFiles(self, get_all=True):
-    """Returns a list of strings, uncommitted files in the git tree.
-
-    Args:
-      get_all: a boolean, if True - get information about all different
-               uncommitted files. If False - return as soon as any kind of
-               uncommitted files is detected.
-    """
-    details = []
-    self.work_git.update_index('-q',
-                               '--unmerged',
-                               '--ignore-missing',
-                               '--refresh')
-    if self.IsRebaseInProgress():
-      details.append("rebase in progress")
-      if not get_all:
-        return details
+    def UncommitedFiles(self, get_all=True):
+        """Returns a list of strings, uncommitted files in the git tree.
 
-    changes = self.work_git.DiffZ('diff-index', '--cached', HEAD).keys()
-    if changes:
-      details.extend(changes)
-      if not get_all:
-        return details
+        Args:
+          get_all: a boolean, if True - get information about all different
+                   uncommitted files. If False - return as soon as any kind of
+                   uncommitted files is detected.
+        """
+        details = []
+        self.work_git.update_index('-q',
+                                   '--unmerged',
+                                   '--ignore-missing',
+                                   '--refresh')
+        if self.IsRebaseInProgress():
+            details.append("rebase in progress")
+            if not get_all:
+                return details
+
+        changes = self.work_git.DiffZ('diff-index', '--cached', HEAD).keys()
+        if changes:
+            details.extend(changes)
+            if not get_all:
+                return details
+
+        changes = self.work_git.DiffZ('diff-files').keys()
+        if changes:
+            details.extend(changes)
+            if not get_all:
+                return details
+
+        changes = self.work_git.LsOthers()
+        if changes:
+            details.extend(changes)
 
-    changes = self.work_git.DiffZ('diff-files').keys()
-    if changes:
-      details.extend(changes)
-      if not get_all:
         return details
 
-    changes = self.work_git.LsOthers()
-    if changes:
-      details.extend(changes)
+    def HasChanges(self):
+        """Returns true if there are uncommitted changes.
+        """
+        if self.UncommitedFiles(get_all=False):
+            return True
+        else:
+            return False
 
-    return details
+    def PrintWorkTreeStatus(self, output_redir=None, quiet=False):
+        """Prints the status of the repository to stdout.
 
-  def HasChanges(self):
-    """Returns true if there are uncommitted changes.
-    """
-    if self.UncommitedFiles(get_all=False):
-      return True
-    else:
-      return False
-
-  def PrintWorkTreeStatus(self, output_redir=None, quiet=False):
-    """Prints the status of the repository to stdout.
-
-    Args:
-      output: If specified, redirect the output to this object.
-      quiet:  If True then only print the project name.  Do not print
-              the modified files, branch name, etc.
-    """
-    if not os.path.isdir(self.worktree):
-      if output_redir is None:
-        output_redir = sys.stdout
-      print(file=output_redir)
-      print('project %s/' % self.relpath, file=output_redir)
-      print('  missing (run "repo sync")', file=output_redir)
-      return
-
-    self.work_git.update_index('-q',
-                               '--unmerged',
-                               '--ignore-missing',
-                               '--refresh')
-    rb = self.IsRebaseInProgress()
-    di = self.work_git.DiffZ('diff-index', '-M', '--cached', HEAD)
-    df = self.work_git.DiffZ('diff-files')
-    do = self.work_git.LsOthers()
-    if not rb and not di and not df and not do and not self.CurrentBranch:
-      return 'CLEAN'
-
-    out = StatusColoring(self.config)
-    if output_redir is not None:
-      out.redirect(output_redir)
-    out.project('project %-40s', self.relpath + '/ ')
-
-    if quiet:
-      out.nl()
-      return 'DIRTY'
-
-    branch = self.CurrentBranch
-    if branch is None:
-      out.nobranch('(*** NO BRANCH ***)')
-    else:
-      out.branch('branch %s', branch)
-    out.nl()
-
-    if rb:
-      out.important('prior sync failed; rebase still in progress')
-      out.nl()
-
-    paths = list()
-    paths.extend(di.keys())
-    paths.extend(df.keys())
-    paths.extend(do)
-
-    for p in sorted(set(paths)):
-      try:
-        i = di[p]
-      except KeyError:
-        i = None
-
-      try:
-        f = df[p]
-      except KeyError:
-        f = None
-
-      if i:
-        i_status = i.status.upper()
-      else:
-        i_status = '-'
-
-      if f:
-        f_status = f.status.lower()
-      else:
-        f_status = '-'
-
-      if i and i.src_path:
-        line = ' %s%s\t%s => %s (%s%%)' % (i_status, f_status,
-                                           i.src_path, p, i.level)
-      else:
-        line = ' %s%s\t%s' % (i_status, f_status, p)
-
-      if i and not f:
-        out.added('%s', line)
-      elif (i and f) or (not i and f):
-        out.changed('%s', line)
-      elif not i and not f:
-        out.untracked('%s', line)
-      else:
-        out.write('%s', line)
-      out.nl()
-
-    return 'DIRTY'
-
-  def PrintWorkTreeDiff(self, absolute_paths=False):
-    """Prints the status of the repository to stdout.
-    """
-    out = DiffColoring(self.config)
-    cmd = ['diff']
-    if out.is_on:
-      cmd.append('--color')
-    cmd.append(HEAD)
-    if absolute_paths:
-      cmd.append('--src-prefix=a/%s/' % self.relpath)
-      cmd.append('--dst-prefix=b/%s/' % self.relpath)
-    cmd.append('--')
-    p = GitCommand(self,
-                   cmd,
-                   capture_stdout=True,
-                   capture_stderr=True)
-    has_diff = False
-    for line in p.process.stdout:
-      if not has_diff:
-        out.nl()
-        out.project('project %s/' % self.relpath)
+        Args:
+          output: If specified, redirect the output to this object.
+          quiet:  If True then only print the project name.  Do not print
+                  the modified files, branch name, etc.
+        """
+        if not os.path.isdir(self.worktree):
+            if output_redir is None:
+                output_redir = sys.stdout
+            print(file=output_redir)
+            print('project %s/' % self.relpath, file=output_redir)
+            print('  missing (run "repo sync")', file=output_redir)
+            return
+
+        self.work_git.update_index('-q',
+                                   '--unmerged',
+                                   '--ignore-missing',
+                                   '--refresh')
+        rb = self.IsRebaseInProgress()
+        di = self.work_git.DiffZ('diff-index', '-M', '--cached', HEAD)
+        df = self.work_git.DiffZ('diff-files')
+        do = self.work_git.LsOthers()
+        if not rb and not di and not df and not do and not self.CurrentBranch:
+            return 'CLEAN'
+
+        out = StatusColoring(self.config)
+        if output_redir is not None:
+            out.redirect(output_redir)
+        out.project('project %-40s', self.relpath + '/ ')
+
+        if quiet:
+            out.nl()
+            return 'DIRTY'
+
+        branch = self.CurrentBranch
+        if branch is None:
+            out.nobranch('(*** NO BRANCH ***)')
+        else:
+            out.branch('branch %s', branch)
         out.nl()
-        has_diff = True
-      print(line[:-1])
-    p.Wait()
+
+        if rb:
+            out.important('prior sync failed; rebase still in progress')
+            out.nl()
+
+        paths = list()
+        paths.extend(di.keys())
+        paths.extend(df.keys())
+        paths.extend(do)
+
+        for p in sorted(set(paths)):
+            try:
+                i = di[p]
+            except KeyError:
+                i = None
+
+            try:
+                f = df[p]
+            except KeyError:
+                f = None
+
+            if i:
+                i_status = i.status.upper()
+            else:
+                i_status = '-'
+
+            if f:
+                f_status = f.status.lower()
+            else:
+                f_status = '-'
+
+            if i and i.src_path:
+                line = ' %s%s\t%s => %s (%s%%)' % (i_status, f_status,
+                                                   i.src_path, p, i.level)
+            else:
+                line = ' %s%s\t%s' % (i_status, f_status, p)
+
+            if i and not f:
+                out.added('%s', line)
+            elif (i and f) or (not i and f):
+                out.changed('%s', line)
+            elif not i and not f:
+                out.untracked('%s', line)
+            else:
+                out.write('%s', line)
+            out.nl()
+
+        return 'DIRTY'
+
+    def PrintWorkTreeDiff(self, absolute_paths=False):
+        """Prints the status of the repository to stdout.
+        """
+        out = DiffColoring(self.config)
+        cmd = ['diff']
+        if out.is_on:
+            cmd.append('--color')
+        cmd.append(HEAD)
+        if absolute_paths:
+            cmd.append('--src-prefix=a/%s/' % self.relpath)
+            cmd.append('--dst-prefix=b/%s/' % self.relpath)
+        cmd.append('--')
+        p = GitCommand(self,
+                       cmd,
+                       capture_stdout=True,
+                       capture_stderr=True)
+        has_diff = False
+        for line in p.process.stdout:
+            if not has_diff:
+                out.nl()
+                out.project('project %s/' % self.relpath)
+                out.nl()
+                has_diff = True
+            print(line[:-1])
+        p.Wait()
 
 
 # Publish / Upload ##
 
-  def WasPublished(self, branch, all_refs=None):
-    """Was the branch published (uploaded) for code review?
-       If so, returns the SHA-1 hash of the last published
-       state for the branch.
-    """
-    key = R_PUB + branch
-    if all_refs is None:
-      try:
-        return self.bare_git.rev_parse(key)
-      except GitError:
-        return None
-    else:
-      try:
-        return all_refs[key]
-      except KeyError:
+    def WasPublished(self, branch, all_refs=None):
+        """Was the branch published (uploaded) for code review?
+           If so, returns the SHA-1 hash of the last published
+           state for the branch.
+        """
+        key = R_PUB + branch
+        if all_refs is None:
+            try:
+                return self.bare_git.rev_parse(key)
+            except GitError:
+                return None
+        else:
+            try:
+                return all_refs[key]
+            except KeyError:
+                return None
+
+    def CleanPublishedCache(self, all_refs=None):
+        """Prunes any stale published refs.
+        """
+        if all_refs is None:
+            all_refs = self._allrefs
+        heads = set()
+        canrm = {}
+        for name, ref_id in all_refs.items():
+            if name.startswith(R_HEADS):
+                heads.add(name)
+            elif name.startswith(R_PUB):
+                canrm[name] = ref_id
+
+        for name, ref_id in canrm.items():
+            n = name[len(R_PUB):]
+            if R_HEADS + n not in heads:
+                self.bare_git.DeleteRef(name, ref_id)
+
+    def GetUploadableBranches(self, selected_branch=None):
+        """List any branches which can be uploaded for review.
+        """
+        heads = {}
+        pubed = {}
+
+        for name, ref_id in self._allrefs.items():
+            if name.startswith(R_HEADS):
+                heads[name[len(R_HEADS):]] = ref_id
+            elif name.startswith(R_PUB):
+                pubed[name[len(R_PUB):]] = ref_id
+
+        ready = []
+        for branch, ref_id in heads.items():
+            if branch in pubed and pubed[branch] == ref_id:
+                continue
+            if selected_branch and branch != selected_branch:
+                continue
+
+            rb = self.GetUploadableBranch(branch)
+            if rb:
+                ready.append(rb)
+        return ready
+
+    def GetUploadableBranch(self, branch_name):
+        """Get a single uploadable branch, or None.
+        """
+        branch = self.GetBranch(branch_name)
+        base = branch.LocalMerge
+        if branch.LocalMerge:
+            rb = ReviewableBranch(self, branch, base)
+            if rb.commits:
+                return rb
         return None
 
-  def CleanPublishedCache(self, all_refs=None):
-    """Prunes any stale published refs.
-    """
-    if all_refs is None:
-      all_refs = self._allrefs
-    heads = set()
-    canrm = {}
-    for name, ref_id in all_refs.items():
-      if name.startswith(R_HEADS):
-        heads.add(name)
-      elif name.startswith(R_PUB):
-        canrm[name] = ref_id
-
-    for name, ref_id in canrm.items():
-      n = name[len(R_PUB):]
-      if R_HEADS + n not in heads:
-        self.bare_git.DeleteRef(name, ref_id)
-
-  def GetUploadableBranches(self, selected_branch=None):
-    """List any branches which can be uploaded for review.
-    """
-    heads = {}
-    pubed = {}
-
-    for name, ref_id in self._allrefs.items():
-      if name.startswith(R_HEADS):
-        heads[name[len(R_HEADS):]] = ref_id
-      elif name.startswith(R_PUB):
-        pubed[name[len(R_PUB):]] = ref_id
-
-    ready = []
-    for branch, ref_id in heads.items():
-      if branch in pubed and pubed[branch] == ref_id:
-        continue
-      if selected_branch and branch != selected_branch:
-        continue
-
-      rb = self.GetUploadableBranch(branch)
-      if rb:
-        ready.append(rb)
-    return ready
-
-  def GetUploadableBranch(self, branch_name):
-    """Get a single uploadable branch, or None.
-    """
-    branch = self.GetBranch(branch_name)
-    base = branch.LocalMerge
-    if branch.LocalMerge:
-      rb = ReviewableBranch(self, branch, base)
-      if rb.commits:
-        return rb
-    return None
-
-  def UploadForReview(self, branch=None,
-                      people=([], []),
-                      auto_topic=False,
-                      draft=False,
-                      dest_branch=None):
-    """Uploads the named branch for code review.
-    """
-    if branch is None:
-      branch = self.CurrentBranch
-    if branch is None:
-      raise GitError('not currently on a branch')
-
-    branch = self.GetBranch(branch)
-    if not branch.LocalMerge:
-      raise GitError('branch %s does not track a remote' % branch.name)
-    if not branch.remote.review:
-      raise GitError('remote %s has no review url' % branch.remote.name)
-
-    if dest_branch is None:
-      dest_branch = self.dest_branch
-    if dest_branch is None:
-      dest_branch = branch.merge
-    if not dest_branch.startswith(R_HEADS):
-      dest_branch = R_HEADS + dest_branch
-
-    if not branch.remote.projectname:
-      branch.remote.projectname = self.name
-      branch.remote.Save()
-
-    url = branch.remote.ReviewUrl(self.UserEmail)
-    if url is None:
-      raise UploadError('review not configured')
-    cmd = ['push']
-
-    if url.startswith('ssh://'):
-      rp = ['gerrit receive-pack']
-      for e in people[0]:
-        rp.append('--reviewer=%s' % sq(e))
-      for e in people[1]:
-        rp.append('--cc=%s' % sq(e))
-      cmd.append('--receive-pack=%s' % " ".join(rp))
-
-    cmd.append(url)
-
-    if dest_branch.startswith(R_HEADS):
-      dest_branch = dest_branch[len(R_HEADS):]
-
-    upload_type = 'for'
-    if draft:
-      upload_type = 'drafts'
-
-    ref_spec = '%s:refs/%s/%s' % (R_HEADS + branch.name, upload_type,
-                                  dest_branch)
-    if auto_topic:
-      ref_spec = ref_spec + '/' + branch.name
-    if not url.startswith('ssh://'):
-      rp = ['r=%s' % p for p in people[0]] + \
-           ['cc=%s' % p for p in people[1]]
-      if rp:
-        ref_spec = ref_spec + '%' + ','.join(rp)
-    cmd.append(ref_spec)
-
-    if GitCommand(self, cmd, bare=True).Wait() != 0:
-      raise UploadError('Upload failed')
-
-    msg = "posted to %s for %s" % (branch.remote.review, dest_branch)
-    self.bare_git.UpdateRef(R_PUB + branch.name,
-                            R_HEADS + branch.name,
-                            message=msg)
+    def UploadForReview(self, branch=None,
+                        people=([], []),
+                        auto_topic=False,
+                        draft=False,
+                        dest_branch=None):
+        """Uploads the named branch for code review.
+        """
+        if branch is None:
+            branch = self.CurrentBranch
+        if branch is None:
+            raise GitError('not currently on a branch')
+
+        branch = self.GetBranch(branch)
+        if not branch.LocalMerge:
+            raise GitError('branch %s does not track a remote' % branch.name)
+        if not branch.remote.review:
+            raise GitError('remote %s has no review url' % branch.remote.name)
+
+        if dest_branch is None:
+            dest_branch = self.dest_branch
+        if dest_branch is None:
+            dest_branch = branch.merge
+        if not dest_branch.startswith(R_HEADS):
+            dest_branch = R_HEADS + dest_branch
+
+        if not branch.remote.projectname:
+            branch.remote.projectname = self.name
+            branch.remote.Save()
+
+        url = branch.remote.ReviewUrl(self.UserEmail)
+        if url is None:
+            raise UploadError('review not configured')
+        cmd = ['push']
+
+        if url.startswith('ssh://'):
+            rp = ['gerrit receive-pack']
+            for e in people[0]:
+                rp.append('--reviewer=%s' % sq(e))
+            for e in people[1]:
+                rp.append('--cc=%s' % sq(e))
+            cmd.append('--receive-pack=%s' % " ".join(rp))
+
+        cmd.append(url)
+
+        if dest_branch.startswith(R_HEADS):
+            dest_branch = dest_branch[len(R_HEADS):]
+
+        upload_type = 'for'
+        if draft:
+            upload_type = 'drafts'
+
+        ref_spec = '%s:refs/%s/%s' % (R_HEADS + branch.name, upload_type,
+                                      dest_branch)
+        if auto_topic:
+            ref_spec = ref_spec + '/' + branch.name
+        if not url.startswith('ssh://'):
+            rp = ['r=%s' % p for p in people[0]] + \
+                 ['cc=%s' % p for p in people[1]]
+            if rp:
+                ref_spec = ref_spec + '%' + ','.join(rp)
+        cmd.append(ref_spec)
+
+        if GitCommand(self, cmd, bare=True).Wait() != 0:
+            raise UploadError('Upload failed')
+
+        msg = "posted to %s for %s" % (branch.remote.review, dest_branch)
+        self.bare_git.UpdateRef(R_PUB + branch.name,
+                                R_HEADS + branch.name,
+                                message=msg)
 
 
 # Sync ##
 
-  def _ExtractArchive(self, tarpath, path=None):
-    """Extract the given tar on its current location
+    def _ExtractArchive(self, tarpath, path=None):
+        """Extract the given tar on its current location
 
-    Args:
-        - tarpath: The path to the actual tar file
+        Args:
+            - tarpath: The path to the actual tar file
 
-    """
-    try:
-      with tarfile.open(tarpath, 'r') as tar:
-        tar.extractall(path=path)
-        return True
-    except (IOError, tarfile.TarError) as e:
-      _error("Cannot extract archive %s: %s", tarpath, str(e))
-    return False
-
-  def Sync_NetworkHalf(self,
-                       quiet=False,
-                       is_new=None,
-                       current_branch_only=False,
-                       force_sync=False,
-                       clone_bundle=True,
-                       no_tags=False,
-                       archive=False,
-                       optimized_fetch=False,
-                       prune=False):
-    """Perform only the network IO portion of the sync process.
-       Local working directory/branch state is not affected.
-    """
-    if archive and not isinstance(self, MetaProject):
-      if self.remote.url.startswith(('http://', 'https://')):
-        _error("%s: Cannot fetch archives from http/https remotes.", self.name)
+        """
+        try:
+            with tarfile.open(tarpath, 'r') as tar:
+                tar.extractall(path=path)
+                return True
+        except (IOError, tarfile.TarError) as e:
+            _error("Cannot extract archive %s: %s", tarpath, str(e))
         return False
 
-      name = self.relpath.replace('\\', '/')
-      name = name.replace('/', '_')
-      tarpath = '%s.tar' % name
-      topdir = self.manifest.topdir
+    def Sync_NetworkHalf(self,
+                         quiet=False,
+                         is_new=None,
+                         current_branch_only=False,
+                         force_sync=False,
+                         clone_bundle=True,
+                         no_tags=False,
+                         archive=False,
+                         optimized_fetch=False,
+                         prune=False):
+        """Perform only the network IO portion of the sync process.
+           Local working directory/branch state is not affected.
+        """
+        if archive and not isinstance(self, MetaProject):
+            if self.remote.url.startswith(('http://', 'https://')):
+                _error("%s: Cannot fetch archives from http/https remotes.", self.name)
+                return False
+
+            name = self.relpath.replace('\\', '/')
+            name = name.replace('/', '_')
+            tarpath = '%s.tar' % name
+            topdir = self.manifest.topdir
 
-      try:
-        self._FetchArchive(tarpath, cwd=topdir)
-      except GitError as e:
-        _error('%s', e)
-        return False
+            try:
+                self._FetchArchive(tarpath, cwd=topdir)
+            except GitError as e:
+                _error('%s', e)
+                return False
 
-      # From now on, we only need absolute tarpath
-      tarpath = os.path.join(topdir, tarpath)
+            # From now on, we only need absolute tarpath
+            tarpath = os.path.join(topdir, tarpath)
+
+            if not self._ExtractArchive(tarpath, path=topdir):
+                return False
+            try:
+                os.remove(tarpath)
+            except OSError as e:
+                _warn("Cannot remove archive %s: %s", tarpath, str(e))
+            self._CopyAndLinkFiles()
+            return True
+        if is_new is None:
+            is_new = not self.Exists
+        if is_new:
+            self._InitGitDir(force_sync=force_sync)
+        else:
+            self._UpdateHooks()
+        self._InitRemote()
+
+        if is_new:
+            alt = os.path.join(self.gitdir, 'objects/info/alternates')
+            try:
+                fd = open(alt, 'rb')
+                try:
+                    alt_dir = fd.readline().rstrip()
+                finally:
+                    fd.close()
+            except IOError:
+                alt_dir = None
+        else:
+            alt_dir = None
+
+        if clone_bundle \
+                and alt_dir is None \
+                and self._ApplyCloneBundle(initial=is_new, quiet=quiet):
+            is_new = False
+
+        if not current_branch_only:
+            if self.sync_c:
+                current_branch_only = True
+            elif not self.manifest._loaded:
+                # Manifest cannot check defaults until it syncs.
+                current_branch_only = False
+            elif self.manifest.default.sync_c:
+                current_branch_only = True
+
+        if self.clone_depth:
+            depth = self.clone_depth
+        else:
+            depth = self.manifest.manifestProject.config.GetString(
+                'repo.depth')
+
+        need_to_fetch = not (optimized_fetch and
+                             (ID_RE.match(self.revisionExpr) and
+                              self._CheckForSha1()))
+        if (need_to_fetch and
+            not self._RemoteFetch(initial=is_new, quiet=quiet, alt_dir=alt_dir,
+                                  current_branch_only=current_branch_only,
+                                  no_tags=no_tags, prune=prune, depth=depth)):
+            return False
+
+        if self.worktree:
+            self._InitMRef()
+        else:
+            self._InitMirrorHead()
+            try:
+                os.remove(os.path.join(self.gitdir, 'FETCH_HEAD'))
+            except OSError:
+                pass
+        return True
+
+    def PostRepoUpgrade(self):
+        self._InitHooks()
+
+    def _CopyAndLinkFiles(self):
+        if self.manifest.isGitcClient:
+            return
+        for copyfile in self.copyfiles:
+            copyfile._Copy()
+        for linkfile in self.linkfiles:
+            linkfile._Link()
+
+    def GetCommitRevisionId(self):
+        """Get revisionId of a commit.
+
+        Use this method instead of GetRevisionId to get the id of the commit rather
+        than the id of the current git object (for example, a tag)
+
+        """
+        if not self.revisionExpr.startswith(R_TAGS):
+            return self.GetRevisionId(self._allrefs)
 
-      if not self._ExtractArchive(tarpath, path=topdir):
-        return False
-      try:
-        os.remove(tarpath)
-      except OSError as e:
-        _warn("Cannot remove archive %s: %s", tarpath, str(e))
-      self._CopyAndLinkFiles()
-      return True
-    if is_new is None:
-      is_new = not self.Exists
-    if is_new:
-      self._InitGitDir(force_sync=force_sync)
-    else:
-      self._UpdateHooks()
-    self._InitRemote()
-
-    if is_new:
-      alt = os.path.join(self.gitdir, 'objects/info/alternates')
-      try:
-        fd = open(alt, 'rb')
         try:
-          alt_dir = fd.readline().rstrip()
-        finally:
-          fd.close()
-      except IOError:
-        alt_dir = None
-    else:
-      alt_dir = None
-
-    if clone_bundle \
-            and alt_dir is None \
-            and self._ApplyCloneBundle(initial=is_new, quiet=quiet):
-      is_new = False
-
-    if not current_branch_only:
-      if self.sync_c:
-        current_branch_only = True
-      elif not self.manifest._loaded:
-        # Manifest cannot check defaults until it syncs.
-        current_branch_only = False
-      elif self.manifest.default.sync_c:
-        current_branch_only = True
-
-    if self.clone_depth:
-      depth = self.clone_depth
-    else:
-      depth = self.manifest.manifestProject.config.GetString('repo.depth')
-
-    need_to_fetch = not (optimized_fetch and
-                         (ID_RE.match(self.revisionExpr) and
-                          self._CheckForSha1()))
-    if (need_to_fetch and
-        not self._RemoteFetch(initial=is_new, quiet=quiet, alt_dir=alt_dir,
-                              current_branch_only=current_branch_only,
-                              no_tags=no_tags, prune=prune, depth=depth)):
-      return False
-
-    if self.worktree:
-      self._InitMRef()
-    else:
-      self._InitMirrorHead()
-      try:
-        os.remove(os.path.join(self.gitdir, 'FETCH_HEAD'))
-      except OSError:
-        pass
-    return True
-
-  def PostRepoUpgrade(self):
-    self._InitHooks()
-
-  def _CopyAndLinkFiles(self):
-    if self.manifest.isGitcClient:
-      return
-    for copyfile in self.copyfiles:
-      copyfile._Copy()
-    for linkfile in self.linkfiles:
-      linkfile._Link()
-
-  def GetCommitRevisionId(self):
-    """Get revisionId of a commit.
-
-    Use this method instead of GetRevisionId to get the id of the commit rather
-    than the id of the current git object (for example, a tag)
+            return self.bare_git.rev_list(self.revisionExpr, '-1')[0]
+        except GitError:
+            raise ManifestInvalidRevisionError('revision %s in %s not found' %
+                                               (self.revisionExpr, self.name))
 
-    """
-    if not self.revisionExpr.startswith(R_TAGS):
-      return self.GetRevisionId(self._allrefs)
+    def GetRevisionId(self, all_refs=None):
+        if self.revisionId:
+            return self.revisionId
 
-    try:
-      return self.bare_git.rev_list(self.revisionExpr, '-1')[0]
-    except GitError:
-      raise ManifestInvalidRevisionError('revision %s in %s not found' %
-                                         (self.revisionExpr, self.name))
+        rem = self.GetRemote(self.remote.name)
+        rev = rem.ToLocal(self.revisionExpr)
 
-  def GetRevisionId(self, all_refs=None):
-    if self.revisionId:
-      return self.revisionId
+        if all_refs is not None and rev in all_refs:
+            return all_refs[rev]
 
-    rem = self.GetRemote(self.remote.name)
-    rev = rem.ToLocal(self.revisionExpr)
+        try:
+            return self.bare_git.rev_parse('--verify', '%s^0' % rev)
+        except GitError:
+            raise ManifestInvalidRevisionError('revision %s in %s not found' %
+                                               (self.revisionExpr, self.name))
+
+    def Sync_LocalHalf(self, syncbuf, force_sync=False):
+        """Perform only the local IO portion of the sync process.
+           Network access is not required.
+        """
+        self._InitWorkTree(force_sync=force_sync)
+        all_refs = self.bare_ref.all
+        self.CleanPublishedCache(all_refs)
+        revid = self.GetRevisionId(all_refs)
 
-    if all_refs is not None and rev in all_refs:
-      return all_refs[rev]
+        def _doff():
+            self._FastForward(revid)
+            self._CopyAndLinkFiles()
 
-    try:
-      return self.bare_git.rev_parse('--verify', '%s^0' % rev)
-    except GitError:
-      raise ManifestInvalidRevisionError('revision %s in %s not found' %
-                                         (self.revisionExpr, self.name))
-
-  def Sync_LocalHalf(self, syncbuf, force_sync=False):
-    """Perform only the local IO portion of the sync process.
-       Network access is not required.
-    """
-    self._InitWorkTree(force_sync=force_sync)
-    all_refs = self.bare_ref.all
-    self.CleanPublishedCache(all_refs)
-    revid = self.GetRevisionId(all_refs)
-
-    def _doff():
-      self._FastForward(revid)
-      self._CopyAndLinkFiles()
-
-    head = self.work_git.GetHead()
-    if head.startswith(R_HEADS):
-      branch = head[len(R_HEADS):]
-      try:
-        head = all_refs[head]
-      except KeyError:
-        head = None
-    else:
-      branch = None
-
-    if branch is None or syncbuf.detach_head:
-      # Currently on a detached HEAD.  The user is assumed to
-      # not have any local modifications worth worrying about.
-      #
-      if self.IsRebaseInProgress():
-        syncbuf.fail(self, _PriorSyncFailedError())
-        return
-
-      if head == revid:
-        # No changes; don't do anything further.
-        # Except if the head needs to be detached
+        head = self.work_git.GetHead()
+        if head.startswith(R_HEADS):
+            branch = head[len(R_HEADS):]
+            try:
+                head = all_refs[head]
+            except KeyError:
+                head = None
+        else:
+            branch = None
+
+        if branch is None or syncbuf.detach_head:
+            # Currently on a detached HEAD.  The user is assumed to
+            # not have any local modifications worth worrying about.
+            #
+            if self.IsRebaseInProgress():
+                syncbuf.fail(self, _PriorSyncFailedError())
+                return
+
+            if head == revid:
+                # No changes; don't do anything further.
+                # Except if the head needs to be detached
+                #
+                if not syncbuf.detach_head:
+                    # The copy/linkfile config may have changed.
+                    self._CopyAndLinkFiles()
+                    return
+            else:
+                lost = self._revlist(not_rev(revid), HEAD)
+                if lost:
+                    syncbuf.info(self, "discarding %d commits", len(lost))
+
+            try:
+                self._Checkout(revid, quiet=True)
+            except GitError as e:
+                syncbuf.fail(self, e)
+                return
+            self._CopyAndLinkFiles()
+            return
+
+        if head == revid:
+            # No changes; don't do anything further.
+            #
+            # The copy/linkfile config may have changed.
+            self._CopyAndLinkFiles()
+            return
+
+        branch = self.GetBranch(branch)
+
+        if not branch.LocalMerge:
+            # The current branch has no tracking configuration.
+            # Jump off it to a detached HEAD.
+            #
+            syncbuf.info(self,
+                         "leaving %s; does not track upstream",
+                         branch.name)
+            try:
+                self._Checkout(revid, quiet=True)
+            except GitError as e:
+                syncbuf.fail(self, e)
+                return
+            self._CopyAndLinkFiles()
+            return
+
+        upstream_gain = self._revlist(not_rev(HEAD), revid)
+        pub = self.WasPublished(branch.name, all_refs)
+        if pub:
+            not_merged = self._revlist(not_rev(revid), pub)
+            if not_merged:
+                if upstream_gain:
+                    # The user has published this branch and some of those
+                    # commits are not yet merged upstream.  We do not want
+                    # to rewrite the published commits so we punt.
+                    #
+                    syncbuf.fail(self,
+                                 "branch %s is published (but not merged) and is now "
+                                 "%d commits behind" % (branch.name, len(upstream_gain)))
+                return
+            elif pub == head:
+                # All published commits are merged, and thus we are a
+                # strict subset.  We can fast-forward safely.
+                #
+                syncbuf.later1(self, _doff)
+                return
+
+        # Examine the local commits not in the remote.  Find the
+        # last one attributed to this user, if any.
         #
-        if not syncbuf.detach_head:
-          # The copy/linkfile config may have changed.
-          self._CopyAndLinkFiles()
-          return
-      else:
-        lost = self._revlist(not_rev(revid), HEAD)
-        if lost:
-          syncbuf.info(self, "discarding %d commits", len(lost))
-
-      try:
-        self._Checkout(revid, quiet=True)
-      except GitError as e:
-        syncbuf.fail(self, e)
-        return
-      self._CopyAndLinkFiles()
-      return
-
-    if head == revid:
-      # No changes; don't do anything further.
-      #
-      # The copy/linkfile config may have changed.
-      self._CopyAndLinkFiles()
-      return
-
-    branch = self.GetBranch(branch)
-
-    if not branch.LocalMerge:
-      # The current branch has no tracking configuration.
-      # Jump off it to a detached HEAD.
-      #
-      syncbuf.info(self,
-                   "leaving %s; does not track upstream",
-                   branch.name)
-      try:
-        self._Checkout(revid, quiet=True)
-      except GitError as e:
-        syncbuf.fail(self, e)
-        return
-      self._CopyAndLinkFiles()
-      return
-
-    upstream_gain = self._revlist(not_rev(HEAD), revid)
-    pub = self.WasPublished(branch.name, all_refs)
-    if pub:
-      not_merged = self._revlist(not_rev(revid), pub)
-      if not_merged:
-        if upstream_gain:
-          # The user has published this branch and some of those
-          # commits are not yet merged upstream.  We do not want
-          # to rewrite the published commits so we punt.
-          #
-          syncbuf.fail(self,
-                       "branch %s is published (but not merged) and is now "
-                       "%d commits behind" % (branch.name, len(upstream_gain)))
-        return
-      elif pub == head:
-        # All published commits are merged, and thus we are a
-        # strict subset.  We can fast-forward safely.
+        local_changes = self._revlist(not_rev(revid), HEAD, format='%H %ce')
+        last_mine = None
+        cnt_mine = 0
+        for commit in local_changes:
+            commit_id, committer_email = commit.decode('utf-8').split(' ', 1)
+            if committer_email == self.UserEmail:
+                last_mine = commit_id
+                cnt_mine += 1
+
+        if not upstream_gain and cnt_mine == len(local_changes):
+            return
+
+        if self.IsDirty(consider_untracked=False):
+            syncbuf.fail(self, _DirtyError())
+            return
+
+        # If the upstream switched on us, warn the user.
         #
-        syncbuf.later1(self, _doff)
-        return
-
-    # Examine the local commits not in the remote.  Find the
-    # last one attributed to this user, if any.
-    #
-    local_changes = self._revlist(not_rev(revid), HEAD, format='%H %ce')
-    last_mine = None
-    cnt_mine = 0
-    for commit in local_changes:
-      commit_id, committer_email = commit.decode('utf-8').split(' ', 1)
-      if committer_email == self.UserEmail:
-        last_mine = commit_id
-        cnt_mine += 1
-
-    if not upstream_gain and cnt_mine == len(local_changes):
-      return
-
-    if self.IsDirty(consider_untracked=False):
-      syncbuf.fail(self, _DirtyError())
-      return
-
-    # If the upstream switched on us, warn the user.
-    #
-    if branch.merge != self.revisionExpr:
-      if branch.merge and self.revisionExpr:
-        syncbuf.info(self,
-                     'manifest switched %s...%s',
-                     branch.merge,
-                     self.revisionExpr)
-      elif branch.merge:
-        syncbuf.info(self,
-                     'manifest no longer tracks %s',
-                     branch.merge)
-
-    if cnt_mine < len(local_changes):
-      # Upstream rebased.  Not everything in HEAD
-      # was created by this user.
-      #
-      syncbuf.info(self,
-                   "discarding %d commits removed from upstream",
-                   len(local_changes) - cnt_mine)
-
-    branch.remote = self.GetRemote(self.remote.name)
-    if not ID_RE.match(self.revisionExpr):
-      # in case of manifest sync the revisionExpr might be a SHA1
-      branch.merge = self.revisionExpr
-      if not branch.merge.startswith('refs/'):
-        branch.merge = R_HEADS + branch.merge
-    branch.Save()
-
-    if cnt_mine > 0 and self.rebase:
-      def _dorebase():
-        self._Rebase(upstream='%s^1' % last_mine, onto=revid)
-        self._CopyAndLinkFiles()
-      syncbuf.later2(self, _dorebase)
-    elif local_changes:
-      try:
-        self._ResetHard(revid)
-        self._CopyAndLinkFiles()
-      except GitError as e:
-        syncbuf.fail(self, e)
-        return
-    else:
-      syncbuf.later1(self, _doff)
-
-  def AddCopyFile(self, src, dest, absdest):
-    # dest should already be an absolute path, but src is project relative
-    # make src an absolute path
-    abssrc = os.path.join(self.worktree, src)
-    self.copyfiles.append(_CopyFile(src, dest, abssrc, absdest))
-
-  def AddLinkFile(self, src, dest, absdest):
-    # dest should already be an absolute path, but src is project relative
-    # make src relative path to dest
-    absdestdir = os.path.dirname(absdest)
-    relsrc = os.path.relpath(os.path.join(self.worktree, src), absdestdir)
-    self.linkfiles.append(_LinkFile(self.worktree, src, dest, relsrc, absdest))
-
-  def AddAnnotation(self, name, value, keep):
-    self.annotations.append(_Annotation(name, value, keep))
-
-  def DownloadPatchSet(self, change_id, patch_id):
-    """Download a single patch set of a single change to FETCH_HEAD.
-    """
-    remote = self.GetRemote(self.remote.name)
-
-    cmd = ['fetch', remote.name]
-    cmd.append('refs/changes/%2.2d/%d/%d'
-               % (change_id % 100, change_id, patch_id))
-    if GitCommand(self, cmd, bare=True).Wait() != 0:
-      return None
-    return DownloadedChange(self,
-                            self.GetRevisionId(),
-                            change_id,
-                            patch_id,
-                            self.bare_git.rev_parse('FETCH_HEAD'))
+        if branch.merge != self.revisionExpr:
+            if branch.merge and self.revisionExpr:
+                syncbuf.info(self,
+                             'manifest switched %s...%s',
+                             branch.merge,
+                             self.revisionExpr)
+            elif branch.merge:
+                syncbuf.info(self,
+                             'manifest no longer tracks %s',
+                             branch.merge)
+
+        if cnt_mine < len(local_changes):
+            # Upstream rebased.  Not everything in HEAD
+            # was created by this user.
+            #
+            syncbuf.info(self,
+                         "discarding %d commits removed from upstream",
+                         len(local_changes) - cnt_mine)
+
+        branch.remote = self.GetRemote(self.remote.name)
+        if not ID_RE.match(self.revisionExpr):
+            # in case of manifest sync the revisionExpr might be a SHA1
+            branch.merge = self.revisionExpr
+            if not branch.merge.startswith('refs/'):
+                branch.merge = R_HEADS + branch.merge
+        branch.Save()
+
+        if cnt_mine > 0 and self.rebase:
+            def _dorebase():
+                self._Rebase(upstream='%s^1' % last_mine, onto=revid)
+                self._CopyAndLinkFiles()
+            syncbuf.later2(self, _dorebase)
+        elif local_changes:
+            try:
+                self._ResetHard(revid)
+                self._CopyAndLinkFiles()
+            except GitError as e:
+                syncbuf.fail(self, e)
+                return
+        else:
+            syncbuf.later1(self, _doff)
+
+    def AddCopyFile(self, src, dest, absdest):
+        # dest should already be an absolute path, but src is project relative
+        # make src an absolute path
+        abssrc = os.path.join(self.worktree, src)
+        self.copyfiles.append(_CopyFile(src, dest, abssrc, absdest))
+
+    def AddLinkFile(self, src, dest, absdest):
+        # dest should already be an absolute path, but src is project relative
+        # make src relative path to dest
+        absdestdir = os.path.dirname(absdest)
+        relsrc = os.path.relpath(os.path.join(self.worktree, src), absdestdir)
+        self.linkfiles.append(
+            _LinkFile(self.worktree, src, dest, relsrc, absdest))
+
+    def AddAnnotation(self, name, value, keep):
+        self.annotations.append(_Annotation(name, value, keep))
+
+    def DownloadPatchSet(self, change_id, patch_id):
+        """Download a single patch set of a single change to FETCH_HEAD.
+        """
+        remote = self.GetRemote(self.remote.name)
+
+        cmd = ['fetch', remote.name]
+        cmd.append('refs/changes/%2.2d/%d/%d'
+                   % (change_id % 100, change_id, patch_id))
+        if GitCommand(self, cmd, bare=True).Wait() != 0:
+            return None
+        return DownloadedChange(self,
+                                self.GetRevisionId(),
+                                change_id,
+                                patch_id,
+                                self.bare_git.rev_parse('FETCH_HEAD'))
 
 
 # Branch Management ##
 
-  def StartBranch(self, name, branch_merge=''):
-    """Create a new branch off the manifest's revision.
-    """
-    if not branch_merge:
-      branch_merge = self.revisionExpr
-    head = self.work_git.GetHead()
-    if head == (R_HEADS + name):
-      return True
-
-    all_refs = self.bare_ref.all
-    if R_HEADS + name in all_refs:
-      return GitCommand(self,
-                        ['checkout', name, '--'],
-                        capture_stdout=True,
-                        capture_stderr=True).Wait() == 0
-
-    branch = self.GetBranch(name)
-    branch.remote = self.GetRemote(self.remote.name)
-    branch.merge = branch_merge
-    if not branch.merge.startswith('refs/') and not ID_RE.match(branch_merge):
-      branch.merge = R_HEADS + branch_merge
-    revid = self.GetRevisionId(all_refs)
-
-    if head.startswith(R_HEADS):
-      try:
-        head = all_refs[head]
-      except KeyError:
-        head = None
-    if revid and head and revid == head:
-      ref = os.path.join(self.gitdir, R_HEADS + name)
-      try:
-        os.makedirs(os.path.dirname(ref))
-      except OSError:
-        pass
-      _lwrite(ref, '%s\n' % revid)
-      _lwrite(os.path.join(self.worktree, '.git', HEAD),
-              'ref: %s%s\n' % (R_HEADS, name))
-      branch.Save()
-      return True
-
-    if GitCommand(self,
-                  ['checkout', '-b', branch.name, revid],
-                  capture_stdout=True,
-                  capture_stderr=True).Wait() == 0:
-      branch.Save()
-      return True
-    return False
-
-  def CheckoutBranch(self, name):
-    """Checkout a local topic branch.
-
-        Args:
-          name: The name of the branch to checkout.
+    def StartBranch(self, name, branch_merge=''):
+        """Create a new branch off the manifest's revision.
+        """
+        if not branch_merge:
+            branch_merge = self.revisionExpr
+        head = self.work_git.GetHead()
+        if head == (R_HEADS + name):
+            return True
 
-        Returns:
-          True if the checkout succeeded; False if it didn't; None if the branch
-          didn't exist.
-    """
-    rev = R_HEADS + name
-    head = self.work_git.GetHead()
-    if head == rev:
-      # Already on the branch
-      #
-      return True
-
-    all_refs = self.bare_ref.all
-    try:
-      revid = all_refs[rev]
-    except KeyError:
-      # Branch does not exist in this project
-      #
-      return None
-
-    if head.startswith(R_HEADS):
-      try:
-        head = all_refs[head]
-      except KeyError:
-        head = None
-
-    if head == revid:
-      # Same revision; just update HEAD to point to the new
-      # target branch, but otherwise take no other action.
-      #
-      _lwrite(os.path.join(self.worktree, '.git', HEAD),
-              'ref: %s%s\n' % (R_HEADS, name))
-      return True
-
-    return GitCommand(self,
-                      ['checkout', name, '--'],
+        all_refs = self.bare_ref.all
+        if R_HEADS + name in all_refs:
+            return GitCommand(self,
+                              ['checkout', name, '--'],
+                              capture_stdout=True,
+                              capture_stderr=True).Wait() == 0
+
+        branch = self.GetBranch(name)
+        branch.remote = self.GetRemote(self.remote.name)
+        branch.merge = branch_merge
+        if not branch.merge.startswith('refs/') and not ID_RE.match(branch_merge):
+            branch.merge = R_HEADS + branch_merge
+        revid = self.GetRevisionId(all_refs)
+
+        if head.startswith(R_HEADS):
+            try:
+                head = all_refs[head]
+            except KeyError:
+                head = None
+        if revid and head and revid == head:
+            ref = os.path.join(self.gitdir, R_HEADS + name)
+            try:
+                os.makedirs(os.path.dirname(ref))
+            except OSError:
+                pass
+            _lwrite(ref, '%s\n' % revid)
+            _lwrite(os.path.join(self.worktree, '.git', HEAD),
+                    'ref: %s%s\n' % (R_HEADS, name))
+            branch.Save()
+            return True
+
+        if GitCommand(self,
+                      ['checkout', '-b', branch.name, revid],
                       capture_stdout=True,
-                      capture_stderr=True).Wait() == 0
+                      capture_stderr=True).Wait() == 0:
+            branch.Save()
+            return True
+        return False
 
-  def AbandonBranch(self, name):
-    """Destroy a local topic branch.
+    def CheckoutBranch(self, name):
+        """Checkout a local topic branch.
 
-    Args:
-      name: The name of the branch to abandon.
+            Args:
+              name: The name of the branch to checkout.
 
-    Returns:
-      True if the abandon succeeded; False if it didn't; None if the branch
-      didn't exist.
-    """
-    rev = R_HEADS + name
-    all_refs = self.bare_ref.all
-    if rev not in all_refs:
-      # Doesn't exist
-      return None
-
-    head = self.work_git.GetHead()
-    if head == rev:
-      # We can't destroy the branch while we are sitting
-      # on it.  Switch to a detached HEAD.
-      #
-      head = all_refs[head]
-
-      revid = self.GetRevisionId(all_refs)
-      if head == revid:
-        _lwrite(os.path.join(self.worktree, '.git', HEAD),
-                '%s\n' % revid)
-      else:
-        self._Checkout(revid, quiet=True)
-
-    return GitCommand(self,
-                      ['branch', '-D', name],
-                      capture_stdout=True,
-                      capture_stderr=True).Wait() == 0
+            Returns:
+              True if the checkout succeeded; False if it didn't; None if the branch
+              didn't exist.
+        """
+        rev = R_HEADS + name
+        head = self.work_git.GetHead()
+        if head == rev:
+            # Already on the branch
+            #
+            return True
 
-  def PruneHeads(self):
-    """Prune any topic branches already merged into upstream.
-    """
-    cb = self.CurrentBranch
-    kill = []
-    left = self._allrefs
-    for name in left.keys():
-      if name.startswith(R_HEADS):
-        name = name[len(R_HEADS):]
-        if cb is None or name != cb:
-          kill.append(name)
-
-    rev = self.GetRevisionId(left)
-    if cb is not None \
-       and not self._revlist(HEAD + '...' + rev) \
-       and not self.IsDirty(consider_untracked=False):
-      self.work_git.DetachHead(HEAD)
-      kill.append(cb)
-
-    if kill:
-      old = self.bare_git.GetHead()
-
-      try:
-        self.bare_git.DetachHead(rev)
-
-        b = ['branch', '-d']
-        b.extend(kill)
-        b = GitCommand(self, b, bare=True,
-                       capture_stdout=True,
-                       capture_stderr=True)
-        b.Wait()
-      finally:
-        if ID_RE.match(old):
-          self.bare_git.DetachHead(old)
-        else:
-          self.bare_git.SetHead(old)
+        all_refs = self.bare_ref.all
+        try:
+            revid = all_refs[rev]
+        except KeyError:
+            # Branch does not exist in this project
+            #
+            return None
+
+        if head.startswith(R_HEADS):
+            try:
+                head = all_refs[head]
+            except KeyError:
+                head = None
+
+        if head == revid:
+            # Same revision; just update HEAD to point to the new
+            # target branch, but otherwise take no other action.
+            #
+            _lwrite(os.path.join(self.worktree, '.git', HEAD),
+                    'ref: %s%s\n' % (R_HEADS, name))
+            return True
+
+        return GitCommand(self,
+                          ['checkout', name, '--'],
+                          capture_stdout=True,
+                          capture_stderr=True).Wait() == 0
+
+    def AbandonBranch(self, name):
+        """Destroy a local topic branch.
+
+        Args:
+          name: The name of the branch to abandon.
+
+        Returns:
+          True if the abandon succeeded; False if it didn't; None if the branch
+          didn't exist.
+        """
+        rev = R_HEADS + name
+        all_refs = self.bare_ref.all
+        if rev not in all_refs:
+            # Doesn't exist
+            return None
+
+        head = self.work_git.GetHead()
+        if head == rev:
+            # We can't destroy the branch while we are sitting
+            # on it.  Switch to a detached HEAD.
+            #
+            head = all_refs[head]
+
+            revid = self.GetRevisionId(all_refs)
+            if head == revid:
+                _lwrite(os.path.join(self.worktree, '.git', HEAD),
+                        '%s\n' % revid)
+            else:
+                self._Checkout(revid, quiet=True)
+
+        return GitCommand(self,
+                          ['branch', '-D', name],
+                          capture_stdout=True,
+                          capture_stderr=True).Wait() == 0
+
+    def PruneHeads(self):
+        """Prune any topic branches already merged into upstream.
+        """
+        cb = self.CurrentBranch
+        kill = []
         left = self._allrefs
+        for name in left.keys():
+            if name.startswith(R_HEADS):
+                name = name[len(R_HEADS):]
+                if cb is None or name != cb:
+                    kill.append(name)
+
+        rev = self.GetRevisionId(left)
+        if cb is not None \
+           and not self._revlist(HEAD + '...' + rev) \
+           and not self.IsDirty(consider_untracked=False):
+            self.work_git.DetachHead(HEAD)
+            kill.append(cb)
+
+        if kill:
+            old = self.bare_git.GetHead()
 
-      for branch in kill:
-        if (R_HEADS + branch) not in left:
-          self.CleanPublishedCache()
-          break
+            try:
+                self.bare_git.DetachHead(rev)
+
+                b = ['branch', '-d']
+                b.extend(kill)
+                b = GitCommand(self, b, bare=True,
+                               capture_stdout=True,
+                               capture_stderr=True)
+                b.Wait()
+            finally:
+                if ID_RE.match(old):
+                    self.bare_git.DetachHead(old)
+                else:
+                    self.bare_git.SetHead(old)
+                left = self._allrefs
 
-    if cb and cb not in kill:
-      kill.append(cb)
-    kill.sort()
+            for branch in kill:
+                if (R_HEADS + branch) not in left:
+                    self.CleanPublishedCache()
+                    break
 
-    kept = []
-    for branch in kill:
-      if R_HEADS + branch in left:
-        branch = self.GetBranch(branch)
-        base = branch.LocalMerge
-        if not base:
-          base = rev
-        kept.append(ReviewableBranch(self, branch, base))
-    return kept
+        if cb and cb not in kill:
+            kill.append(cb)
+        kill.sort()
+
+        kept = []
+        for branch in kill:
+            if R_HEADS + branch in left:
+                branch = self.GetBranch(branch)
+                base = branch.LocalMerge
+                if not base:
+                    base = rev
+                kept.append(ReviewableBranch(self, branch, base))
+        return kept
 
 
 # Submodule Management ##
 
-  def GetRegisteredSubprojects(self):
-    result = []
-
-    def rec(subprojects):
-      if not subprojects:
-        return
-      result.extend(subprojects)
-      for p in subprojects:
-        rec(p.subprojects)
-    rec(self.subprojects)
-    return result
-
-  def _GetSubmodules(self):
-    # Unfortunately we cannot call `git submodule status --recursive` here
-    # because the working tree might not exist yet, and it cannot be used
-    # without a working tree in its current implementation.
-
-    def get_submodules(gitdir, rev):
-      # Parse .gitmodules for submodule sub_paths and sub_urls
-      sub_paths, sub_urls = parse_gitmodules(gitdir, rev)
-      if not sub_paths:
-        return []
-      # Run `git ls-tree` to read SHAs of submodule object, which happen to be
-      # revision of submodule repository
-      sub_revs = git_ls_tree(gitdir, rev, sub_paths)
-      submodules = []
-      for sub_path, sub_url in zip(sub_paths, sub_urls):
-        try:
-          sub_rev = sub_revs[sub_path]
-        except KeyError:
-          # Ignore non-exist submodules
-          continue
-        submodules.append((sub_rev, sub_path, sub_url))
-      return submodules
-
-    re_path = re.compile(r'^submodule\.([^.]+)\.path=(.*)$')
-    re_url = re.compile(r'^submodule\.([^.]+)\.url=(.*)$')
-
-    def parse_gitmodules(gitdir, rev):
-      cmd = ['cat-file', 'blob', '%s:.gitmodules' % rev]
-      try:
-        p = GitCommand(None, cmd, capture_stdout=True, capture_stderr=True,
-                       bare=True, gitdir=gitdir)
-      except GitError:
-        return [], []
-      if p.Wait() != 0:
-        return [], []
-
-      gitmodules_lines = []
-      fd, temp_gitmodules_path = tempfile.mkstemp()
-      try:
-        os.write(fd, p.stdout)
-        os.close(fd)
-        cmd = ['config', '--file', temp_gitmodules_path, '--list']
-        p = GitCommand(None, cmd, capture_stdout=True, capture_stderr=True,
-                       bare=True, gitdir=gitdir)
-        if p.Wait() != 0:
-          return [], []
-        gitmodules_lines = p.stdout.split('\n')
-      except GitError:
-        return [], []
-      finally:
-        os.remove(temp_gitmodules_path)
-
-      names = set()
-      paths = {}
-      urls = {}
-      for line in gitmodules_lines:
-        if not line:
-          continue
-        m = re_path.match(line)
-        if m:
-          names.add(m.group(1))
-          paths[m.group(1)] = m.group(2)
-          continue
-        m = re_url.match(line)
-        if m:
-          names.add(m.group(1))
-          urls[m.group(1)] = m.group(2)
-          continue
-      names = sorted(names)
-      return ([paths.get(name, '') for name in names],
-              [urls.get(name, '') for name in names])
-
-    def git_ls_tree(gitdir, rev, paths):
-      cmd = ['ls-tree', rev, '--']
-      cmd.extend(paths)
-      try:
-        p = GitCommand(None, cmd, capture_stdout=True, capture_stderr=True,
-                       bare=True, gitdir=gitdir)
-      except GitError:
-        return []
-      if p.Wait() != 0:
-        return []
-      objects = {}
-      for line in p.stdout.split('\n'):
-        if not line.strip():
-          continue
-        object_rev, object_path = line.split()[2:4]
-        objects[object_path] = object_rev
-      return objects
+    def GetRegisteredSubprojects(self):
+        result = []
+
+        def rec(subprojects):
+            if not subprojects:
+                return
+            result.extend(subprojects)
+            for p in subprojects:
+                rec(p.subprojects)
+        rec(self.subprojects)
+        return result
+
+    def _GetSubmodules(self):
+        # Unfortunately we cannot call `git submodule status --recursive` here
+        # because the working tree might not exist yet, and it cannot be used
+        # without a working tree in its current implementation.
+
+        def get_submodules(gitdir, rev):
+            # Parse .gitmodules for submodule sub_paths and sub_urls
+            sub_paths, sub_urls = parse_gitmodules(gitdir, rev)
+            if not sub_paths:
+                return []
+            # Run `git ls-tree` to read SHAs of submodule object, which happen to be
+            # revision of submodule repository
+            sub_revs = git_ls_tree(gitdir, rev, sub_paths)
+            submodules = []
+            for sub_path, sub_url in zip(sub_paths, sub_urls):
+                try:
+                    sub_rev = sub_revs[sub_path]
+                except KeyError:
+                    # Ignore non-exist submodules
+                    continue
+                submodules.append((sub_rev, sub_path, sub_url))
+            return submodules
+
+        re_path = re.compile(r'^submodule\.([^.]+)\.path=(.*)$')
+        re_url = re.compile(r'^submodule\.([^.]+)\.url=(.*)$')
+
+        def parse_gitmodules(gitdir, rev):
+            cmd = ['cat-file', 'blob', '%s:.gitmodules' % rev]
+            try:
+                p = GitCommand(None, cmd, capture_stdout=True, capture_stderr=True,
+                               bare=True, gitdir=gitdir)
+            except GitError:
+                return [], []
+            if p.Wait() != 0:
+                return [], []
+
+            gitmodules_lines = []
+            fd, temp_gitmodules_path = tempfile.mkstemp()
+            try:
+                os.write(fd, p.stdout)
+                os.close(fd)
+                cmd = ['config', '--file', temp_gitmodules_path, '--list']
+                p = GitCommand(None, cmd, capture_stdout=True, capture_stderr=True,
+                               bare=True, gitdir=gitdir)
+                if p.Wait() != 0:
+                    return [], []
+                gitmodules_lines = p.stdout.split('\n')
+            except GitError:
+                return [], []
+            finally:
+                os.remove(temp_gitmodules_path)
+
+            names = set()
+            paths = {}
+            urls = {}
+            for line in gitmodules_lines:
+                if not line:
+                    continue
+                m = re_path.match(line)
+                if m:
+                    names.add(m.group(1))
+                    paths[m.group(1)] = m.group(2)
+                    continue
+                m = re_url.match(line)
+                if m:
+                    names.add(m.group(1))
+                    urls[m.group(1)] = m.group(2)
+                    continue
+            names = sorted(names)
+            return ([paths.get(name, '') for name in names],
+                    [urls.get(name, '') for name in names])
+
+        def git_ls_tree(gitdir, rev, paths):
+            cmd = ['ls-tree', rev, '--']
+            cmd.extend(paths)
+            try:
+                p = GitCommand(None, cmd, capture_stdout=True, capture_stderr=True,
+                               bare=True, gitdir=gitdir)
+            except GitError:
+                return []
+            if p.Wait() != 0:
+                return []
+            objects = {}
+            for line in p.stdout.split('\n'):
+                if not line.strip():
+                    continue
+                object_rev, object_path = line.split()[2:4]
+                objects[object_path] = object_rev
+            return objects
 
-    try:
-      rev = self.GetRevisionId()
-    except GitError:
-      return []
-    return get_submodules(self.gitdir, rev)
-
-  def GetDerivedSubprojects(self):
-    result = []
-    if not self.Exists:
-      # If git repo does not exist yet, querying its submodules will
-      # mess up its states; so return here.
-      return result
-    for rev, path, url in self._GetSubmodules():
-      name = self.manifest.GetSubprojectName(self, path)
-      relpath, worktree, gitdir, objdir = \
-          self.manifest.GetSubprojectPaths(self, name, path)
-      project = self.manifest.paths.get(relpath)
-      if project:
-        result.extend(project.GetDerivedSubprojects())
-        continue
-
-      remote = RemoteSpec(self.remote.name,
-                          url=url,
-                          pushUrl=self.remote.pushUrl,
-                          review=self.remote.review,
-                          revision=self.remote.revision)
-      subproject = Project(manifest=self.manifest,
-                           name=name,
-                           remote=remote,
-                           gitdir=gitdir,
-                           objdir=objdir,
-                           worktree=worktree,
-                           relpath=relpath,
-                           revisionExpr=rev,
-                           revisionId=rev,
-                           rebase=self.rebase,
-                           groups=self.groups,
-                           sync_c=self.sync_c,
-                           sync_s=self.sync_s,
-                           parent=self,
-                           is_derived=True)
-      result.append(subproject)
-      result.extend(subproject.GetDerivedSubprojects())
-    return result
+        try:
+            rev = self.GetRevisionId()
+        except GitError:
+            return []
+        return get_submodules(self.gitdir, rev)
+
+    def GetDerivedSubprojects(self):
+        result = []
+        if not self.Exists:
+            # If git repo does not exist yet, querying its submodules will
+            # mess up its states; so return here.
+            return result
+        for rev, path, url in self._GetSubmodules():
+            name = self.manifest.GetSubprojectName(self, path)
+            relpath, worktree, gitdir, objdir = \
+                self.manifest.GetSubprojectPaths(self, name, path)
+            project = self.manifest.paths.get(relpath)
+            if project:
+                result.extend(project.GetDerivedSubprojects())
+                continue
+
+            remote = RemoteSpec(self.remote.name,
+                                url=url,
+                                pushUrl=self.remote.pushUrl,
+                                review=self.remote.review,
+                                revision=self.remote.revision)
+            subproject = Project(manifest=self.manifest,
+                                 name=name,
+                                 remote=remote,
+                                 gitdir=gitdir,
+                                 objdir=objdir,
+                                 worktree=worktree,
+                                 relpath=relpath,
+                                 revisionExpr=rev,
+                                 revisionId=rev,
+                                 rebase=self.rebase,
+                                 groups=self.groups,
+                                 sync_c=self.sync_c,
+                                 sync_s=self.sync_s,
+                                 parent=self,
+                                 is_derived=True)
+            result.append(subproject)
+            result.extend(subproject.GetDerivedSubprojects())
+        return result
 
 
 # Direct Git Commands ##
-  def _CheckForSha1(self):
-    try:
-      # if revision (sha or tag) is not present then following function
-      # throws an error.
-      self.bare_git.rev_parse('--verify', '%s^0' % self.revisionExpr)
-      return True
-    except GitError:
-      # There is no such persistent revision. We have to fetch it.
-      return False
-
-  def _FetchArchive(self, tarpath, cwd=None):
-    cmd = ['archive', '-v', '-o', tarpath]
-    cmd.append('--remote=%s' % self.remote.url)
-    cmd.append('--prefix=%s/' % self.relpath)
-    cmd.append(self.revisionExpr)
-
-    command = GitCommand(self, cmd, cwd=cwd,
-                         capture_stdout=True,
-                         capture_stderr=True)
-
-    if command.Wait() != 0:
-      raise GitError('git archive %s: %s' % (self.name, command.stderr))
-
-  def _RemoteFetch(self, name=None,
-                   current_branch_only=False,
-                   initial=False,
-                   quiet=False,
-                   alt_dir=None,
-                   no_tags=False,
-                   prune=False,
-                   depth=None):
-
-    is_sha1 = False
-    tag_name = None
-    # The depth should not be used when fetching to a mirror because
-    # it will result in a shallow repository that cannot be cloned or
-    # fetched from.
-    # The repo project should also never be synced with partial depth.
-    if self.manifest.IsMirror or self.relpath == '.repo/repo':
-      depth = None
-
-    if depth:
-      current_branch_only = True
-
-    if ID_RE.match(self.revisionExpr) is not None:
-      is_sha1 = True
-
-    if current_branch_only:
-      if self.revisionExpr.startswith(R_TAGS):
-        # this is a tag and its sha1 value should never change
-        tag_name = self.revisionExpr[len(R_TAGS):]
-
-      if is_sha1 or tag_name is not None:
-        if self._CheckForSha1():
-          return True
-      if is_sha1 and not depth:
-        # When syncing a specific commit and --depth is not set:
-        # * if upstream is explicitly specified and is not a sha1, fetch only
-        #   upstream as users expect only upstream to be fetch.
-        #   Note: The commit might not be in upstream in which case the sync
-        #   will fail.
-        # * otherwise, fetch all branches to make sure we end up with the
-        #   specific commit.
-        if self.upstream:
-          current_branch_only = not ID_RE.match(self.upstream)
-        else:
-          current_branch_only = False
-
-    if not name:
-      name = self.remote.name
+    def _CheckForSha1(self):
+        try:
+            # if revision (sha or tag) is not present then following function
+            # throws an error.
+            self.bare_git.rev_parse('--verify', '%s^0' % self.revisionExpr)
+            return True
+        except GitError:
+            # There is no such persistent revision. We have to fetch it.
+            return False
+
+    def _FetchArchive(self, tarpath, cwd=None):
+        cmd = ['archive', '-v', '-o', tarpath]
+        cmd.append('--remote=%s' % self.remote.url)
+        cmd.append('--prefix=%s/' % self.relpath)
+        cmd.append(self.revisionExpr)
+
+        command = GitCommand(self, cmd, cwd=cwd,
+                             capture_stdout=True,
+                             capture_stderr=True)
+
+        if command.Wait() != 0:
+            raise GitError('git archive %s: %s' % (self.name, command.stderr))
+
+    def _RemoteFetch(self, name=None,
+                     current_branch_only=False,
+                     initial=False,
+                     quiet=False,
+                     alt_dir=None,
+                     no_tags=False,
+                     prune=False,
+                     depth=None):
+
+        is_sha1 = False
+        tag_name = None
+        # The depth should not be used when fetching to a mirror because
+        # it will result in a shallow repository that cannot be cloned or
+        # fetched from.
+        # The repo project should also never be synced with partial depth.
+        if self.manifest.IsMirror or self.relpath == '.repo/repo':
+            depth = None
+
+        if depth:
+            current_branch_only = True
+
+        if ID_RE.match(self.revisionExpr) is not None:
+            is_sha1 = True
+
+        if current_branch_only:
+            if self.revisionExpr.startswith(R_TAGS):
+                # this is a tag and its sha1 value should never change
+                tag_name = self.revisionExpr[len(R_TAGS):]
+
+            if is_sha1 or tag_name is not None:
+                if self._CheckForSha1():
+                    return True
+            if is_sha1 and not depth:
+                # When syncing a specific commit and --depth is not set:
+                # * if upstream is explicitly specified and is not a sha1, fetch only
+                #   upstream as users expect only upstream to be fetch.
+                #   Note: The commit might not be in upstream in which case the sync
+                #   will fail.
+                # * otherwise, fetch all branches to make sure we end up with the
+                #   specific commit.
+                if self.upstream:
+                    current_branch_only = not ID_RE.match(self.upstream)
+                else:
+                    current_branch_only = False
 
-    ssh_proxy = False
-    remote = self.GetRemote(name)
-    if remote.PreConnectFetch():
-      ssh_proxy = True
+        if not name:
+            name = self.remote.name
 
-    if initial:
-      if alt_dir and 'objects' == os.path.basename(alt_dir):
-        ref_dir = os.path.dirname(alt_dir)
-        packed_refs = os.path.join(self.gitdir, 'packed-refs')
+        ssh_proxy = False
         remote = self.GetRemote(name)
-
-        all_refs = self.bare_ref.all
-        ids = set(all_refs.values())
-        tmp = set()
-
-        for r, ref_id in GitRefs(ref_dir).all.items():
-          if r not in all_refs:
-            if r.startswith(R_TAGS) or remote.WritesTo(r):
-              all_refs[r] = ref_id
-              ids.add(ref_id)
-              continue
-
-          if ref_id in ids:
-            continue
-
-          r = 'refs/_alt/%s' % ref_id
-          all_refs[r] = ref_id
-          ids.add(ref_id)
-          tmp.add(r)
-
-        tmp_packed = ''
-        old_packed = ''
-
-        for r in sorted(all_refs):
-          line = '%s %s\n' % (all_refs[r], r)
-          tmp_packed += line
-          if r not in tmp:
-            old_packed += line
-
-        _lwrite(packed_refs, tmp_packed)
-      else:
-        alt_dir = None
-
-    cmd = ['fetch']
-
-    if depth:
-      cmd.append('--depth=%s' % depth)
-    else:
-      # If this repo has shallow objects, then we don't know which refs have
-      # shallow objects or not. Tell git to unshallow all fetched refs.  Don't
-      # do this with projects that don't have shallow objects, since it is less
-      # efficient.
-      if os.path.exists(os.path.join(self.gitdir, 'shallow')):
-        cmd.append('--depth=2147483647')
-
-    if quiet:
-      cmd.append('--quiet')
-    if not self.worktree:
-      cmd.append('--update-head-ok')
-    cmd.append(name)
-
-    # If using depth then we should not get all the tags since they may
-    # be outside of the depth.
-    if no_tags or depth:
-      cmd.append('--no-tags')
-    else:
-      cmd.append('--tags')
-
-    if prune:
-      cmd.append('--prune')
-
-    spec = []
-    if not current_branch_only:
-      # Fetch whole repo
-      spec.append(str((u'+refs/heads/*:') + remote.ToLocal('refs/heads/*')))
-    elif tag_name is not None:
-      spec.append('tag')
-      spec.append(tag_name)
-
-    if not self.manifest.IsMirror:
-      branch = self.revisionExpr
-      if is_sha1 and depth and git_require((1, 8, 3)):
-        # Shallow checkout of a specific commit, fetch from that commit and not
-        # the heads only as the commit might be deeper in the history.
-        spec.append(branch)
-      else:
-        if is_sha1:
-          branch = self.upstream
-        if branch is not None and branch.strip():
-          if not branch.startswith('refs/'):
-            branch = R_HEADS + branch
-          spec.append(str((u'+%s:' % branch) + remote.ToLocal(branch)))
-    cmd.extend(spec)
-
-    ok = False
-    for _i in range(2):
-      gitcmd = GitCommand(self, cmd, bare=True, ssh_proxy=ssh_proxy)
-      ret = gitcmd.Wait()
-      if ret == 0:
-        ok = True
-        break
-      # If needed, run the 'git remote prune' the first time through the loop
-      elif (not _i and
-            "error:" in gitcmd.stderr and
-            "git remote prune" in gitcmd.stderr):
-        prunecmd = GitCommand(self, ['remote', 'prune', name], bare=True,
-                              ssh_proxy=ssh_proxy)
-        ret = prunecmd.Wait()
-        if ret:
-          break
-        continue
-      elif current_branch_only and is_sha1 and ret == 128:
-        # Exit code 128 means "couldn't find the ref you asked for"; if we're
-        # in sha1 mode, we just tried sync'ing from the upstream field; it
-        # doesn't exist, thus abort the optimization attempt and do a full sync.
-        break
-      elif ret < 0:
-        # Git died with a signal, exit immediately
-        break
-      time.sleep(random.randint(30, 45))
-
-    if initial:
-      if alt_dir:
-        if old_packed != '':
-          _lwrite(packed_refs, old_packed)
+        if remote.PreConnectFetch():
+            ssh_proxy = True
+
+        if initial:
+            if alt_dir and 'objects' == os.path.basename(alt_dir):
+                ref_dir = os.path.dirname(alt_dir)
+                packed_refs = os.path.join(self.gitdir, 'packed-refs')
+                remote = self.GetRemote(name)
+
+                all_refs = self.bare_ref.all
+                ids = set(all_refs.values())
+                tmp = set()
+
+                for r, ref_id in GitRefs(ref_dir).all.items():
+                    if r not in all_refs:
+                        if r.startswith(R_TAGS) or remote.WritesTo(r):
+                            all_refs[r] = ref_id
+                            ids.add(ref_id)
+                            continue
+
+                    if ref_id in ids:
+                        continue
+
+                    r = 'refs/_alt/%s' % ref_id
+                    all_refs[r] = ref_id
+                    ids.add(ref_id)
+                    tmp.add(r)
+
+                tmp_packed = ''
+                old_packed = ''
+
+                for r in sorted(all_refs):
+                    line = '%s %s\n' % (all_refs[r], r)
+                    tmp_packed += line
+                    if r not in tmp:
+                        old_packed += line
+
+                _lwrite(packed_refs, tmp_packed)
+            else:
+                alt_dir = None
+
+        cmd = ['fetch']
+
+        if depth:
+            cmd.append('--depth=%s' % depth)
         else:
-          os.remove(packed_refs)
-      self.bare_git.pack_refs('--all', '--prune')
-
-    if is_sha1 and current_branch_only:
-      # We just synced the upstream given branch; verify we
-      # got what we wanted, else trigger a second run of all
-      # refs.
-      if not self._CheckForSha1():
-        if current_branch_only and depth:
-          # Sync the current branch only with depth set to None
-          return self._RemoteFetch(name=name,
-                                   current_branch_only=current_branch_only,
-                                   initial=False, quiet=quiet, alt_dir=alt_dir,
-                                   depth=None)
+            # If this repo has shallow objects, then we don't know which refs have
+            # shallow objects or not. Tell git to unshallow all fetched refs.  Don't
+            # do this with projects that don't have shallow objects, since it is less
+            # efficient.
+            if os.path.exists(os.path.join(self.gitdir, 'shallow')):
+                cmd.append('--depth=2147483647')
+
+        if quiet:
+            cmd.append('--quiet')
+        if not self.worktree:
+            cmd.append('--update-head-ok')
+        cmd.append(name)
+
+        # If using depth then we should not get all the tags since they may
+        # be outside of the depth.
+        if no_tags or depth:
+            cmd.append('--no-tags')
         else:
-          # Avoid infinite recursion: sync all branches with depth set to None
-          return self._RemoteFetch(name=name, current_branch_only=False,
-                                   initial=False, quiet=quiet, alt_dir=alt_dir,
-                                   depth=None)
-
-    return ok
-
-  def _ApplyCloneBundle(self, initial=False, quiet=False):
-    if initial and \
-        (self.manifest.manifestProject.config.GetString('repo.depth') or
-         self.clone_depth):
-      return False
-
-    remote = self.GetRemote(self.remote.name)
-    bundle_url = remote.url + '/clone.bundle'
-    bundle_url = GitConfig.ForUser().UrlInsteadOf(bundle_url)
-    if GetSchemeFromUrl(bundle_url) not in ('http', 'https',
-                                            'persistent-http',
-                                            'persistent-https'):
-      return False
-
-    bundle_dst = os.path.join(self.gitdir, 'clone.bundle')
-    bundle_tmp = os.path.join(self.gitdir, 'clone.bundle.tmp')
-
-    exist_dst = os.path.exists(bundle_dst)
-    exist_tmp = os.path.exists(bundle_tmp)
-
-    if not initial and not exist_dst and not exist_tmp:
-      return False
-
-    if not exist_dst:
-      exist_dst = self._FetchBundle(bundle_url, bundle_tmp, bundle_dst, quiet)
-    if not exist_dst:
-      return False
-
-    cmd = ['fetch']
-    if quiet:
-      cmd.append('--quiet')
-    if not self.worktree:
-      cmd.append('--update-head-ok')
-    cmd.append(bundle_dst)
-    for f in remote.fetch:
-      cmd.append(str(f))
-    cmd.append('refs/tags/*:refs/tags/*')
-
-    ok = GitCommand(self, cmd, bare=True).Wait() == 0
-    if os.path.exists(bundle_dst):
-      os.remove(bundle_dst)
-    if os.path.exists(bundle_tmp):
-      os.remove(bundle_tmp)
-    return ok
-
-  def _FetchBundle(self, srcUrl, tmpPath, dstPath, quiet):
-    if os.path.exists(dstPath):
-      os.remove(dstPath)
-
-    cmd = ['curl', '--fail', '--output', tmpPath, '--netrc', '--location']
-    if quiet:
-      cmd += ['--silent']
-    if os.path.exists(tmpPath):
-      size = os.stat(tmpPath).st_size
-      if size >= 1024:
-        cmd += ['--continue-at', '%d' % (size,)]
-      else:
-        os.remove(tmpPath)
-    if 'http_proxy' in os.environ and 'darwin' == sys.platform:
-      cmd += ['--proxy', os.environ['http_proxy']]
-    with GetUrlCookieFile(srcUrl, quiet) as (cookiefile, _proxy):
-      if cookiefile:
-        cmd += ['--cookie', cookiefile, '--cookie-jar', cookiefile]
-      if srcUrl.startswith('persistent-'):
-        srcUrl = srcUrl[len('persistent-'):]
-      cmd += [srcUrl]
-
-      if IsTrace():
-        Trace('%s', ' '.join(cmd))
-      try:
-        proc = subprocess.Popen(cmd)
-      except OSError:
-        return False
+            cmd.append('--tags')
+
+        if prune:
+            cmd.append('--prune')
+
+        spec = []
+        if not current_branch_only:
+            # Fetch whole repo
+            spec.append(str((u'+refs/heads/*:') +
+                            remote.ToLocal('refs/heads/*')))
+        elif tag_name is not None:
+            spec.append('tag')
+            spec.append(tag_name)
+
+        if not self.manifest.IsMirror:
+            branch = self.revisionExpr
+            if is_sha1 and depth and git_require((1, 8, 3)):
+                # Shallow checkout of a specific commit, fetch from that commit and not
+                # the heads only as the commit might be deeper in the history.
+                spec.append(branch)
+            else:
+                if is_sha1:
+                    branch = self.upstream
+                if branch is not None and branch.strip():
+                    if not branch.startswith('refs/'):
+                        branch = R_HEADS + branch
+                    spec.append(
+                        str((u'+%s:' % branch) + remote.ToLocal(branch)))
+        cmd.extend(spec)
+
+        ok = False
+        for _i in range(2):
+            gitcmd = GitCommand(self, cmd, bare=True, ssh_proxy=ssh_proxy)
+            ret = gitcmd.Wait()
+            if ret == 0:
+                ok = True
+                break
+            # If needed, run the 'git remote prune' the first time through the
+            # loop
+            elif (not _i and
+                  "error:" in gitcmd.stderr and
+                  "git remote prune" in gitcmd.stderr):
+                prunecmd = GitCommand(self, ['remote', 'prune', name], bare=True,
+                                      ssh_proxy=ssh_proxy)
+                ret = prunecmd.Wait()
+                if ret:
+                    break
+                continue
+            elif current_branch_only and is_sha1 and ret == 128:
+                # Exit code 128 means "couldn't find the ref you asked for"; if we're
+                # in sha1 mode, we just tried sync'ing from the upstream field; it
+                # doesn't exist, thus abort the optimization attempt and do a
+                # full sync.
+                break
+            elif ret < 0:
+                # Git died with a signal, exit immediately
+                break
+            time.sleep(random.randint(30, 45))
+
+        if initial:
+            if alt_dir:
+                if old_packed != '':
+                    _lwrite(packed_refs, old_packed)
+                else:
+                    os.remove(packed_refs)
+            self.bare_git.pack_refs('--all', '--prune')
+
+        if is_sha1 and current_branch_only:
+            # We just synced the upstream given branch; verify we
+            # got what we wanted, else trigger a second run of all
+            # refs.
+            if not self._CheckForSha1():
+                if current_branch_only and depth:
+                    # Sync the current branch only with depth set to None
+                    return self._RemoteFetch(name=name,
+                                             current_branch_only=current_branch_only,
+                                             initial=False, quiet=quiet, alt_dir=alt_dir,
+                                             depth=None)
+                else:
+                    # Avoid infinite recursion: sync all branches with depth
+                    # set to None
+                    return self._RemoteFetch(name=name, current_branch_only=False,
+                                             initial=False, quiet=quiet, alt_dir=alt_dir,
+                                             depth=None)
+
+        return ok
+
+    def _ApplyCloneBundle(self, initial=False, quiet=False):
+        if initial and \
+            (self.manifest.manifestProject.config.GetString('repo.depth') or
+             self.clone_depth):
+            return False
+
+        remote = self.GetRemote(self.remote.name)
+        bundle_url = remote.url + '/clone.bundle'
+        bundle_url = GitConfig.ForUser().UrlInsteadOf(bundle_url)
+        if GetSchemeFromUrl(bundle_url) not in ('http', 'https',
+                                                'persistent-http',
+                                                'persistent-https'):
+            return False
+
+        bundle_dst = os.path.join(self.gitdir, 'clone.bundle')
+        bundle_tmp = os.path.join(self.gitdir, 'clone.bundle.tmp')
+
+        exist_dst = os.path.exists(bundle_dst)
+        exist_tmp = os.path.exists(bundle_tmp)
+
+        if not initial and not exist_dst and not exist_tmp:
+            return False
+
+        if not exist_dst:
+            exist_dst = self._FetchBundle(
+                bundle_url, bundle_tmp, bundle_dst, quiet)
+        if not exist_dst:
+            return False
+
+        cmd = ['fetch']
+        if quiet:
+            cmd.append('--quiet')
+        if not self.worktree:
+            cmd.append('--update-head-ok')
+        cmd.append(bundle_dst)
+        for f in remote.fetch:
+            cmd.append(str(f))
+        cmd.append('refs/tags/*:refs/tags/*')
+
+        ok = GitCommand(self, cmd, bare=True).Wait() == 0
+        if os.path.exists(bundle_dst):
+            os.remove(bundle_dst)
+        if os.path.exists(bundle_tmp):
+            os.remove(bundle_tmp)
+        return ok
+
+    def _FetchBundle(self, srcUrl, tmpPath, dstPath, quiet):
+        if os.path.exists(dstPath):
+            os.remove(dstPath)
+
+        cmd = ['curl', '--fail', '--output', tmpPath, '--netrc', '--location']
+        if quiet:
+            cmd += ['--silent']
+        if os.path.exists(tmpPath):
+            size = os.stat(tmpPath).st_size
+            if size >= 1024:
+                cmd += ['--continue-at', '%d' % (size,)]
+            else:
+                os.remove(tmpPath)
+        if 'http_proxy' in os.environ and 'darwin' == sys.platform:
+            cmd += ['--proxy', os.environ['http_proxy']]
+        with GetUrlCookieFile(srcUrl, quiet) as (cookiefile, _proxy):
+            if cookiefile:
+                cmd += ['--cookie', cookiefile, '--cookie-jar', cookiefile]
+            if srcUrl.startswith('persistent-'):
+                srcUrl = srcUrl[len('persistent-'):]
+            cmd += [srcUrl]
+
+            if IsTrace():
+                Trace('%s', ' '.join(cmd))
+            try:
+                proc = subprocess.Popen(cmd)
+            except OSError:
+                return False
+
+            curlret = proc.wait()
+
+            if curlret == 22:
+                # From curl man page:
+                # 22: HTTP page not retrieved. The requested url was not found or
+                # returned another error with the HTTP error code being 400 or above.
+                # This return code only appears if -f, --fail is used.
+                if not quiet:
+                    print("Server does not provide clone.bundle; ignoring.",
+                          file=sys.stderr)
+                return False
+
+        if os.path.exists(tmpPath):
+            if curlret == 0 and self._IsValidBundle(tmpPath, quiet):
+                os.rename(tmpPath, dstPath)
+                return True
+            else:
+                os.remove(tmpPath)
+                return False
+        else:
+            return False
 
-      curlret = proc.wait()
+    def _IsValidBundle(self, path, quiet):
+        try:
+            with open(path) as f:
+                if f.read(16) == '# v2 git bundle\n':
+                    return True
+                else:
+                    if not quiet:
+                        print("Invalid clone.bundle file; ignoring.",
+                              file=sys.stderr)
+                    return False
+        except OSError:
+            return False
+
+    def _Checkout(self, rev, quiet=False):
+        cmd = ['checkout']
+        if quiet:
+            cmd.append('-q')
+        cmd.append(rev)
+        cmd.append('--')
+        if GitCommand(self, cmd).Wait() != 0:
+            if self._allrefs:
+                raise GitError('%s checkout %s ' % (self.name, rev))
 
-      if curlret == 22:
-        # From curl man page:
-        # 22: HTTP page not retrieved. The requested url was not found or
-        # returned another error with the HTTP error code being 400 or above.
-        # This return code only appears if -f, --fail is used.
-        if not quiet:
-          print("Server does not provide clone.bundle; ignoring.",
-                file=sys.stderr)
-        return False
+    def _CherryPick(self, rev):
+        cmd = ['cherry-pick']
+        cmd.append(rev)
+        cmd.append('--')
+        if GitCommand(self, cmd).Wait() != 0:
+            if self._allrefs:
+                raise GitError('%s cherry-pick %s ' % (self.name, rev))
+
+    def _Revert(self, rev):
+        cmd = ['revert']
+        cmd.append('--no-edit')
+        cmd.append(rev)
+        cmd.append('--')
+        if GitCommand(self, cmd).Wait() != 0:
+            if self._allrefs:
+                raise GitError('%s revert %s ' % (self.name, rev))
+
+    def _ResetHard(self, rev, quiet=True):
+        cmd = ['reset', '--hard']
+        if quiet:
+            cmd.append('-q')
+        cmd.append(rev)
+        if GitCommand(self, cmd).Wait() != 0:
+            raise GitError('%s reset --hard %s ' % (self.name, rev))
 
-    if os.path.exists(tmpPath):
-      if curlret == 0 and self._IsValidBundle(tmpPath, quiet):
-        os.rename(tmpPath, dstPath)
-        return True
-      else:
-        os.remove(tmpPath)
-        return False
-    else:
-      return False
+    def _Rebase(self, upstream, onto=None):
+        cmd = ['rebase']
+        if onto is not None:
+            cmd.extend(['--onto', onto])
+        cmd.append(upstream)
+        if GitCommand(self, cmd).Wait() != 0:
+            raise GitError('%s rebase %s ' % (self.name, upstream))
 
-  def _IsValidBundle(self, path, quiet):
-    try:
-      with open(path) as f:
-        if f.read(16) == '# v2 git bundle\n':
-          return True
-        else:
-          if not quiet:
-            print("Invalid clone.bundle file; ignoring.", file=sys.stderr)
-          return False
-    except OSError:
-      return False
-
-  def _Checkout(self, rev, quiet=False):
-    cmd = ['checkout']
-    if quiet:
-      cmd.append('-q')
-    cmd.append(rev)
-    cmd.append('--')
-    if GitCommand(self, cmd).Wait() != 0:
-      if self._allrefs:
-        raise GitError('%s checkout %s ' % (self.name, rev))
-
-  def _CherryPick(self, rev):
-    cmd = ['cherry-pick']
-    cmd.append(rev)
-    cmd.append('--')
-    if GitCommand(self, cmd).Wait() != 0:
-      if self._allrefs:
-        raise GitError('%s cherry-pick %s ' % (self.name, rev))
-
-  def _Revert(self, rev):
-    cmd = ['revert']
-    cmd.append('--no-edit')
-    cmd.append(rev)
-    cmd.append('--')
-    if GitCommand(self, cmd).Wait() != 0:
-      if self._allrefs:
-        raise GitError('%s revert %s ' % (self.name, rev))
-
-  def _ResetHard(self, rev, quiet=True):
-    cmd = ['reset', '--hard']
-    if quiet:
-      cmd.append('-q')
-    cmd.append(rev)
-    if GitCommand(self, cmd).Wait() != 0:
-      raise GitError('%s reset --hard %s ' % (self.name, rev))
-
-  def _Rebase(self, upstream, onto=None):
-    cmd = ['rebase']
-    if onto is not None:
-      cmd.extend(['--onto', onto])
-    cmd.append(upstream)
-    if GitCommand(self, cmd).Wait() != 0:
-      raise GitError('%s rebase %s ' % (self.name, upstream))
-
-  def _FastForward(self, head, ffonly=False):
-    cmd = ['merge', head]
-    if ffonly:
-      cmd.append("--ff-only")
-    if GitCommand(self, cmd).Wait() != 0:
-      raise GitError('%s merge %s ' % (self.name, head))
-
-  def _InitGitDir(self, mirror_git=None, force_sync=False):
-    init_git_dir = not os.path.exists(self.gitdir)
-    init_obj_dir = not os.path.exists(self.objdir)
-    try:
-      # Initialize the bare repository, which contains all of the objects.
-      if init_obj_dir:
-        os.makedirs(self.objdir)
-        self.bare_objdir.init()
-
-      # If we have a separate directory to hold refs, initialize it as well.
-      if self.objdir != self.gitdir:
-        if init_git_dir:
-          os.makedirs(self.gitdir)
-
-        if init_obj_dir or init_git_dir:
-          self._ReferenceGitDir(self.objdir, self.gitdir, share_refs=False,
-                                copy_all=True)
+    def _FastForward(self, head, ffonly=False):
+        cmd = ['merge', head]
+        if ffonly:
+            cmd.append("--ff-only")
+        if GitCommand(self, cmd).Wait() != 0:
+            raise GitError('%s merge %s ' % (self.name, head))
+
+    def _InitGitDir(self, mirror_git=None, force_sync=False):
+        init_git_dir = not os.path.exists(self.gitdir)
+        init_obj_dir = not os.path.exists(self.objdir)
         try:
-          self._CheckDirReference(self.objdir, self.gitdir, share_refs=False)
-        except GitError as e:
-          if force_sync:
-            print("Retrying clone after deleting %s" %
-                  self.gitdir, file=sys.stderr)
+            # Initialize the bare repository, which contains all of the
+            # objects.
+            if init_obj_dir:
+                os.makedirs(self.objdir)
+                self.bare_objdir.init()
+
+            # If we have a separate directory to hold refs, initialize it as
+            # well.
+            if self.objdir != self.gitdir:
+                if init_git_dir:
+                    os.makedirs(self.gitdir)
+
+                if init_obj_dir or init_git_dir:
+                    self._ReferenceGitDir(self.objdir, self.gitdir, share_refs=False,
+                                          copy_all=True)
+                try:
+                    self._CheckDirReference(
+                        self.objdir, self.gitdir, share_refs=False)
+                except GitError as e:
+                    if force_sync:
+                        print("Retrying clone after deleting %s" %
+                              self.gitdir, file=sys.stderr)
+                        try:
+                            shutil.rmtree(os.path.realpath(self.gitdir))
+                            if self.worktree and os.path.exists(os.path.realpath
+                                                                (self.worktree)):
+                                shutil.rmtree(os.path.realpath(self.worktree))
+                            return self._InitGitDir(mirror_git=mirror_git, force_sync=False)
+                        except:
+                            raise e
+                    raise e
+
+            if init_git_dir:
+                mp = self.manifest.manifestProject
+                ref_dir = mp.config.GetString('repo.reference') or ''
+
+                if ref_dir or mirror_git:
+                    if not mirror_git:
+                        mirror_git = os.path.join(ref_dir, self.name + '.git')
+                    repo_git = os.path.join(ref_dir, '.repo', 'projects',
+                                            self.relpath + '.git')
+
+                    if os.path.exists(mirror_git):
+                        ref_dir = mirror_git
+
+                    elif os.path.exists(repo_git):
+                        ref_dir = repo_git
+
+                    else:
+                        ref_dir = None
+
+                    if ref_dir:
+                        _lwrite(os.path.join(self.gitdir, 'objects/info/alternates'),
+                                os.path.join(ref_dir, 'objects') + '\n')
+
+                self._UpdateHooks()
+
+                m = self.manifest.manifestProject.config
+                for key in ['user.name', 'user.email']:
+                    if m.Has(key, include_defaults=False):
+                        self.config.SetString(key, m.GetString(key))
+                self.config.SetString(
+                    'filter.lfs.smudge', 'git-lfs smudge --skip -- %f')
+                if self.manifest.IsMirror:
+                    self.config.SetString('core.bare', 'true')
+                else:
+                    self.config.SetString('core.bare', None)
+        except Exception:
+            if init_obj_dir and os.path.exists(self.objdir):
+                shutil.rmtree(self.objdir)
+            if init_git_dir and os.path.exists(self.gitdir):
+                shutil.rmtree(self.gitdir)
+            raise
+
+    def _UpdateHooks(self):
+        if os.path.exists(self.gitdir):
+            self._InitHooks()
+
+    def _InitHooks(self):
+        hooks = os.path.realpath(self._gitdir_path('hooks'))
+        if not os.path.exists(hooks):
+            os.makedirs(hooks)
+        for stock_hook in _ProjectHooks():
+            name = os.path.basename(stock_hook)
+
+            if name in ('commit-msg',) and not self.remote.review \
+                    and self is not self.manifest.manifestProject:
+                # Don't install a Gerrit Code Review hook if this
+                # project does not appear to use it for reviews.
+                #
+                # Since the manifest project is one of those, but also
+                # managed through gerrit, it's excluded
+                continue
+
+            dst = os.path.join(hooks, name)
+            if os.path.islink(dst):
+                continue
+            if os.path.exists(dst):
+                if filecmp.cmp(stock_hook, dst, shallow=False):
+                    os.remove(dst)
+                else:
+                    _warn("%s: Not replacing locally modified %s hook",
+                          self.relpath, name)
+                    continue
             try:
-              shutil.rmtree(os.path.realpath(self.gitdir))
-              if self.worktree and os.path.exists(os.path.realpath
-                                                  (self.worktree)):
-                shutil.rmtree(os.path.realpath(self.worktree))
-              return self._InitGitDir(mirror_git=mirror_git, force_sync=False)
-            except:
-              raise e
-          raise e
-
-      if init_git_dir:
-        mp = self.manifest.manifestProject
-        ref_dir = mp.config.GetString('repo.reference') or ''
-
-        if ref_dir or mirror_git:
-          if not mirror_git:
-            mirror_git = os.path.join(ref_dir, self.name + '.git')
-          repo_git = os.path.join(ref_dir, '.repo', 'projects',
-                                  self.relpath + '.git')
-
-          if os.path.exists(mirror_git):
-            ref_dir = mirror_git
-
-          elif os.path.exists(repo_git):
-            ref_dir = repo_git
-
-          else:
-            ref_dir = None
-
-          if ref_dir:
-            _lwrite(os.path.join(self.gitdir, 'objects/info/alternates'),
-                    os.path.join(ref_dir, 'objects') + '\n')
-
-        self._UpdateHooks()
-
-        m = self.manifest.manifestProject.config
-        for key in ['user.name', 'user.email']:
-          if m.Has(key, include_defaults=False):
-            self.config.SetString(key, m.GetString(key))
-        self.config.SetString('filter.lfs.smudge', 'git-lfs smudge --skip -- %f')
-        if self.manifest.IsMirror:
-          self.config.SetString('core.bare', 'true')
-        else:
-          self.config.SetString('core.bare', None)
-    except Exception:
-      if init_obj_dir and os.path.exists(self.objdir):
-        shutil.rmtree(self.objdir)
-      if init_git_dir and os.path.exists(self.gitdir):
-        shutil.rmtree(self.gitdir)
-      raise
-
-  def _UpdateHooks(self):
-    if os.path.exists(self.gitdir):
-      self._InitHooks()
-
-  def _InitHooks(self):
-    hooks = os.path.realpath(self._gitdir_path('hooks'))
-    if not os.path.exists(hooks):
-      os.makedirs(hooks)
-    for stock_hook in _ProjectHooks():
-      name = os.path.basename(stock_hook)
-
-      if name in ('commit-msg',) and not self.remote.review \
-              and self is not self.manifest.manifestProject:
-        # Don't install a Gerrit Code Review hook if this
-        # project does not appear to use it for reviews.
-        #
-        # Since the manifest project is one of those, but also
-        # managed through gerrit, it's excluded
-        continue
-
-      dst = os.path.join(hooks, name)
-      if os.path.islink(dst):
-        continue
-      if os.path.exists(dst):
-        if filecmp.cmp(stock_hook, dst, shallow=False):
-          os.remove(dst)
-        else:
-          _warn("%s: Not replacing locally modified %s hook",
-                self.relpath, name)
-          continue
-      try:
-        os.symlink(os.path.relpath(stock_hook, os.path.dirname(dst)), dst)
-      except OSError as e:
-        if e.errno == errno.EPERM:
-          raise GitError('filesystem must support symlinks')
-        else:
-          raise
-
-  def _InitRemote(self):
-    if self.remote.url:
-      remote = self.GetRemote(self.remote.name)
-      remote.url = self.remote.url
-      remote.pushUrl = self.remote.pushUrl
-      remote.review = self.remote.review
-      remote.projectname = self.name
-
-      if self.worktree:
-        remote.ResetFetch(mirror=False)
-      else:
-        remote.ResetFetch(mirror=True)
-      remote.Save()
-
-  def _InitMRef(self):
-    if self.manifest.branch:
-      self._InitAnyMRef(R_M + self.manifest.branch)
-
-  def _InitMirrorHead(self):
-    self._InitAnyMRef(HEAD)
-
-  def _InitAnyMRef(self, ref):
-    cur = self.bare_ref.symref(ref)
-
-    if self.revisionId:
-      if cur != '' or self.bare_ref.get(ref) != self.revisionId:
-        msg = 'manifest set to %s' % self.revisionId
-        dst = self.revisionId + '^0'
-        self.bare_git.UpdateRef(ref, dst, message=msg, detach=True)
-    else:
-      remote = self.GetRemote(self.remote.name)
-      dst = remote.ToLocal(self.revisionExpr)
-      if cur != dst:
-        msg = 'manifest set to %s' % self.revisionExpr
-        self.bare_git.symbolic_ref('-m', msg, ref, dst)
-
-  def _CheckDirReference(self, srcdir, destdir, share_refs):
-    symlink_files = self.shareable_files[:]
-    symlink_dirs = self.shareable_dirs[:]
-    if share_refs:
-      symlink_files += self.working_tree_files
-      symlink_dirs += self.working_tree_dirs
-    to_symlink = symlink_files + symlink_dirs
-    for name in set(to_symlink):
-      dst = os.path.realpath(os.path.join(destdir, name))
-      if os.path.lexists(dst):
-        src = os.path.realpath(os.path.join(srcdir, name))
-        # Fail if the links are pointing to the wrong place
-        if src != dst:
-          _error('%s is different in %s vs %s', name, destdir, srcdir)
-          raise GitError('--force-sync not enabled; cannot overwrite a local '
-                         'work tree. If you\'re comfortable with the '
-                         'possibility of losing the work tree\'s git metadata,'
-                         ' use `repo sync --force-sync {0}` to '
-                         'proceed.'.format(self.relpath))
-
-  def _ReferenceGitDir(self, gitdir, dotgit, share_refs, copy_all):
-    """Update |dotgit| to reference |gitdir|, using symlinks where possible.
-
-    Args:
-      gitdir: The bare git repository. Must already be initialized.
-      dotgit: The repository you would like to initialize.
-      share_refs: If true, |dotgit| will store its refs under |gitdir|.
-          Only one work tree can store refs under a given |gitdir|.
-      copy_all: If true, copy all remaining files from |gitdir| -> |dotgit|.
-          This saves you the effort of initializing |dotgit| yourself.
-    """
-    symlink_files = self.shareable_files[:]
-    symlink_dirs = self.shareable_dirs[:]
-    if share_refs:
-      symlink_files += self.working_tree_files
-      symlink_dirs += self.working_tree_dirs
-    to_symlink = symlink_files + symlink_dirs
-
-    to_copy = []
-    if copy_all:
-      to_copy = os.listdir(gitdir)
-
-    dotgit = os.path.realpath(dotgit)
-    for name in set(to_copy).union(to_symlink):
-      try:
-        src = os.path.realpath(os.path.join(gitdir, name))
-        dst = os.path.join(dotgit, name)
-
-        if os.path.lexists(dst):
-          continue
-
-        # If the source dir doesn't exist, create an empty dir.
-        if name in symlink_dirs and not os.path.lexists(src):
-          os.makedirs(src)
-
-        # If the source file doesn't exist, ensure the destination
-        # file doesn't either.
-        if name in symlink_files and not os.path.lexists(src):
-          try:
-            os.remove(dst)
-          except OSError:
-            pass
-
-        if name in to_symlink:
-          os.symlink(os.path.relpath(src, os.path.dirname(dst)), dst)
-        elif copy_all and not os.path.islink(dst):
-          if os.path.isdir(src):
-            shutil.copytree(src, dst)
-          elif os.path.isfile(src):
-            shutil.copy(src, dst)
-      except OSError as e:
-        if e.errno == errno.EPERM:
-          raise DownloadError('filesystem must support symlinks')
+                os.symlink(os.path.relpath(
+                    stock_hook, os.path.dirname(dst)), dst)
+            except OSError as e:
+                if e.errno == errno.EPERM:
+                    raise GitError('filesystem must support symlinks')
+                else:
+                    raise
+
+    def _InitRemote(self):
+        if self.remote.url:
+            remote = self.GetRemote(self.remote.name)
+            remote.url = self.remote.url
+            remote.pushUrl = self.remote.pushUrl
+            remote.review = self.remote.review
+            remote.projectname = self.name
+
+            if self.worktree:
+                remote.ResetFetch(mirror=False)
+            else:
+                remote.ResetFetch(mirror=True)
+            remote.Save()
+
+    def _InitMRef(self):
+        if self.manifest.branch:
+            self._InitAnyMRef(R_M + self.manifest.branch)
+
+    def _InitMirrorHead(self):
+        self._InitAnyMRef(HEAD)
+
+    def _InitAnyMRef(self, ref):
+        cur = self.bare_ref.symref(ref)
+
+        if self.revisionId:
+            if cur != '' or self.bare_ref.get(ref) != self.revisionId:
+                msg = 'manifest set to %s' % self.revisionId
+                dst = self.revisionId + '^0'
+                self.bare_git.UpdateRef(ref, dst, message=msg, detach=True)
         else:
-          raise
+            remote = self.GetRemote(self.remote.name)
+            dst = remote.ToLocal(self.revisionExpr)
+            if cur != dst:
+                msg = 'manifest set to %s' % self.revisionExpr
+                self.bare_git.symbolic_ref('-m', msg, ref, dst)
+
+    def _CheckDirReference(self, srcdir, destdir, share_refs):
+        symlink_files = self.shareable_files[:]
+        symlink_dirs = self.shareable_dirs[:]
+        if share_refs:
+            symlink_files += self.working_tree_files
+            symlink_dirs += self.working_tree_dirs
+        to_symlink = symlink_files + symlink_dirs
+        for name in set(to_symlink):
+            dst = os.path.realpath(os.path.join(destdir, name))
+            if os.path.lexists(dst):
+                src = os.path.realpath(os.path.join(srcdir, name))
+                # Fail if the links are pointing to the wrong place
+                if src != dst:
+                    _error('%s is different in %s vs %s',
+                           name, destdir, srcdir)
+                    raise GitError('--force-sync not enabled; cannot overwrite a local '
+                                   'work tree. If you\'re comfortable with the '
+                                   'possibility of losing the work tree\'s git metadata,'
+                                   ' use `repo sync --force-sync {0}` to '
+                                   'proceed.'.format(self.relpath))
+
+    def _ReferenceGitDir(self, gitdir, dotgit, share_refs, copy_all):
+        """Update |dotgit| to reference |gitdir|, using symlinks where possible.
 
-  def _InitWorkTree(self, force_sync=False):
-    dotgit = os.path.join(self.worktree, '.git')
-    init_dotgit = not os.path.exists(dotgit)
-    try:
-      if init_dotgit:
-        os.makedirs(dotgit)
-        self._ReferenceGitDir(self.gitdir, dotgit, share_refs=True,
-                              copy_all=False)
-
-      try:
-        self._CheckDirReference(self.gitdir, dotgit, share_refs=True)
-      except GitError as e:
-        if force_sync:
-          try:
-            shutil.rmtree(dotgit)
-            return self._InitWorkTree(force_sync=False)
-          except:
-            raise e
-        raise e
-
-      if init_dotgit:
-        _lwrite(os.path.join(dotgit, HEAD), '%s\n' % self.GetRevisionId())
-
-        cmd = ['read-tree', '--reset', '-u']
-        cmd.append('-v')
-        cmd.append(HEAD)
-        if GitCommand(self, cmd).Wait() != 0:
-          raise GitError("cannot initialize work tree")
-
-        self._CopyAndLinkFiles()
-    except Exception:
-      if init_dotgit:
-        shutil.rmtree(dotgit)
-      raise
-
-  def _gitdir_path(self, path):
-    return os.path.realpath(os.path.join(self.gitdir, path))
-
-  def _revlist(self, *args, **kw):
-    a = []
-    a.extend(args)
-    a.append('--')
-    return self.work_git.rev_list(*a, **kw)
-
-  @property
-  def _allrefs(self):
-    return self.bare_ref.all
-
-  def _getLogs(self, rev1, rev2, oneline=False, color=True, pretty_format=None):
-    """Get logs between two revisions of this project."""
-    comp = '..'
-    if rev1:
-      revs = [rev1]
-      if rev2:
-        revs.extend([comp, rev2])
-      cmd = ['log', ''.join(revs)]
-      out = DiffColoring(self.config)
-      if out.is_on and color:
-        cmd.append('--color')
-      if pretty_format is not None:
-        cmd.append('--pretty=format:%s' % pretty_format)
-      if oneline:
-        cmd.append('--oneline')
-
-      try:
-        log = GitCommand(self, cmd, capture_stdout=True, capture_stderr=True)
-        if log.Wait() == 0:
-          return log.stdout
-      except GitError:
-        # worktree may not exist if groups changed for example. In that case,
-        # try in gitdir instead.
-        if not os.path.exists(self.worktree):
-          return self.bare_git.log(*cmd[1:])
-        else:
-          raise
-    return None
-
-  def getAddedAndRemovedLogs(self, toProject, oneline=False, color=True,
-                             pretty_format=None):
-    """Get the list of logs from this revision to given revisionId"""
-    logs = {}
-    selfId = self.GetRevisionId(self._allrefs)
-    toId = toProject.GetRevisionId(toProject._allrefs)
-
-    logs['added'] = self._getLogs(selfId, toId, oneline=oneline, color=color,
-                                  pretty_format=pretty_format)
-    logs['removed'] = self._getLogs(toId, selfId, oneline=oneline, color=color,
-                                    pretty_format=pretty_format)
-    return logs
-
-  class _GitGetByExec(object):
-
-    def __init__(self, project, bare, gitdir):
-      self._project = project
-      self._bare = bare
-      self._gitdir = gitdir
-
-    def LsOthers(self):
-      p = GitCommand(self._project,
-                     ['ls-files',
-                      '-z',
-                      '--others',
-                      '--exclude-standard'],
-                     bare=False,
-                     gitdir=self._gitdir,
-                     capture_stdout=True,
-                     capture_stderr=True)
-      if p.Wait() == 0:
-        out = p.stdout
-        if out:
-          # Backslash is not anomalous
-          return out[:-1].split('\0')  # pylint: disable=W1401
-      return []
-
-    def DiffZ(self, name, *args):
-      cmd = [name]
-      cmd.append('-z')
-      cmd.extend(args)
-      p = GitCommand(self._project,
-                     cmd,
-                     gitdir=self._gitdir,
-                     bare=False,
-                     capture_stdout=True,
-                     capture_stderr=True)
-      try:
-        out = p.process.stdout.read()
-        r = {}
-        if out:
-          out = iter(out[:-1].split('\0'))  # pylint: disable=W1401
-          while out:
+        Args:
+          gitdir: The bare git repository. Must already be initialized.
+          dotgit: The repository you would like to initialize.
+          share_refs: If true, |dotgit| will store its refs under |gitdir|.
+              Only one work tree can store refs under a given |gitdir|.
+          copy_all: If true, copy all remaining files from |gitdir| -> |dotgit|.
+              This saves you the effort of initializing |dotgit| yourself.
+        """
+        symlink_files = self.shareable_files[:]
+        symlink_dirs = self.shareable_dirs[:]
+        if share_refs:
+            symlink_files += self.working_tree_files
+            symlink_dirs += self.working_tree_dirs
+        to_symlink = symlink_files + symlink_dirs
+
+        to_copy = []
+        if copy_all:
+            to_copy = os.listdir(gitdir)
+
+        dotgit = os.path.realpath(dotgit)
+        for name in set(to_copy).union(to_symlink):
             try:
-              info = next(out)
-              path = next(out)
-            except StopIteration:
-              break
-
-            class _Info(object):
-
-              def __init__(self, path, omode, nmode, oid, nid, state):
-                self.path = path
-                self.src_path = None
-                self.old_mode = omode
-                self.new_mode = nmode
-                self.old_id = oid
-                self.new_id = nid
-
-                if len(state) == 1:
-                  self.status = state
-                  self.level = None
+                src = os.path.realpath(os.path.join(gitdir, name))
+                dst = os.path.join(dotgit, name)
+
+                if os.path.lexists(dst):
+                    continue
+
+                # If the source dir doesn't exist, create an empty dir.
+                if name in symlink_dirs and not os.path.lexists(src):
+                    os.makedirs(src)
+
+                # If the source file doesn't exist, ensure the destination
+                # file doesn't either.
+                if name in symlink_files and not os.path.lexists(src):
+                    try:
+                        os.remove(dst)
+                    except OSError:
+                        pass
+
+                if name in to_symlink:
+                    os.symlink(os.path.relpath(src, os.path.dirname(dst)), dst)
+                elif copy_all and not os.path.islink(dst):
+                    if os.path.isdir(src):
+                        shutil.copytree(src, dst)
+                    elif os.path.isfile(src):
+                        shutil.copy(src, dst)
+            except OSError as e:
+                if e.errno == errno.EPERM:
+                    raise DownloadError('filesystem must support symlinks')
                 else:
-                  self.status = state[:1]
-                  self.level = state[1:]
-                  while self.level.startswith('0'):
-                    self.level = self.level[1:]
-
-            info = info[1:].split(' ')
-            info = _Info(path, *info)
-            if info.status in ('R', 'C'):
-              info.src_path = info.path
-              info.path = next(out)
-            r[info.path] = info
-        return r
-      finally:
-        p.Wait()
+                    raise
 
-    def GetHead(self):
-      if self._bare:
-        path = os.path.join(self._project.gitdir, HEAD)
-      else:
-        path = os.path.join(self._project.worktree, '.git', HEAD)
-      try:
-        fd = open(path, 'rb')
-      except IOError as e:
-        raise NoManifestException(path, str(e))
-      try:
-        line = fd.read()
-      finally:
-        fd.close()
-      try:
-        line = line.decode()
-      except AttributeError:
-        pass
-      if line.startswith('ref: '):
-        return line[5:-1]
-      return line[:-1]
-
-    def SetHead(self, ref, message=None):
-      cmdv = []
-      if message is not None:
-        cmdv.extend(['-m', message])
-      cmdv.append(HEAD)
-      cmdv.append(ref)
-      self.symbolic_ref(*cmdv)
-
-    def DetachHead(self, new, message=None):
-      cmdv = ['--no-deref']
-      if message is not None:
-        cmdv.extend(['-m', message])
-      cmdv.append(HEAD)
-      cmdv.append(new)
-      self.update_ref(*cmdv)
-
-    def UpdateRef(self, name, new, old=None,
-                  message=None,
-                  detach=False):
-      cmdv = []
-      if message is not None:
-        cmdv.extend(['-m', message])
-      if detach:
-        cmdv.append('--no-deref')
-      cmdv.append(name)
-      cmdv.append(new)
-      if old is not None:
-        cmdv.append(old)
-      self.update_ref(*cmdv)
-
-    def DeleteRef(self, name, old=None):
-      if not old:
-        old = self.rev_parse(name)
-      self.update_ref('-d', name, old)
-      self._project.bare_ref.deleted(name)
-
-    def rev_list(self, *args, **kw):
-      if 'format' in kw:
-        cmdv = ['log', '--pretty=format:%s' % kw['format']]
-      else:
-        cmdv = ['rev-list']
-      cmdv.extend(args)
-      p = GitCommand(self._project,
-                     cmdv,
-                     bare=self._bare,
-                     gitdir=self._gitdir,
-                     capture_stdout=True,
-                     capture_stderr=True)
-      r = []
-      for line in p.process.stdout:
-        if line[-1] == '\n':
-          line = line[:-1]
-        r.append(line)
-      if p.Wait() != 0:
-        raise GitError('%s rev-list %s: %s' %
-                       (self._project.name, str(args), p.stderr))
-      return r
-
-    def __getattr__(self, name):
-      """Allow arbitrary git commands using pythonic syntax.
-
-      This allows you to do things like:
-        git_obj.rev_parse('HEAD')
-
-      Since we don't have a 'rev_parse' method defined, the __getattr__ will
-      run.  We'll replace the '_' with a '-' and try to run a git command.
-      Any other positional arguments will be passed to the git command, and the
-      following keyword arguments are supported:
-        config: An optional dict of git config options to be passed with '-c'.
-
-      Args:
-        name: The name of the git command to call.  Any '_' characters will
-            be replaced with '-'.
-
-      Returns:
-        A callable object that will try to call git with the named command.
-      """
-      name = name.replace('_', '-')
-
-      def runner(*args, **kwargs):
-        cmdv = []
-        config = kwargs.pop('config', None)
-        for k in kwargs:
-          raise TypeError('%s() got an unexpected keyword argument %r'
-                          % (name, k))
-        if config is not None:
-          if not git_require((1, 7, 2)):
-            raise ValueError('cannot set config on command line for %s()'
-                             % name)
-          for k, v in config.items():
-            cmdv.append('-c')
-            cmdv.append('%s=%s' % (k, v))
-        cmdv.append(name)
-        cmdv.extend(args)
-        p = GitCommand(self._project,
-                       cmdv,
-                       bare=self._bare,
-                       gitdir=self._gitdir,
-                       capture_stdout=True,
-                       capture_stderr=True)
-        if p.Wait() != 0:
-          raise GitError('%s %s: %s' %
-                         (self._project.name, name, p.stderr))
-        r = p.stdout
+    def _InitWorkTree(self, force_sync=False):
+        dotgit = os.path.join(self.worktree, '.git')
+        init_dotgit = not os.path.exists(dotgit)
         try:
-          r = r.decode('utf-8')
-        except AttributeError:
-          pass
-        if r.endswith('\n') and r.index('\n') == len(r) - 1:
-          return r[:-1]
-        return r
-      return runner
+            if init_dotgit:
+                os.makedirs(dotgit)
+                self._ReferenceGitDir(self.gitdir, dotgit, share_refs=True,
+                                      copy_all=False)
+
+            try:
+                self._CheckDirReference(self.gitdir, dotgit, share_refs=True)
+            except GitError as e:
+                if force_sync:
+                    try:
+                        shutil.rmtree(dotgit)
+                        return self._InitWorkTree(force_sync=False)
+                    except:
+                        raise e
+                raise e
+
+            if init_dotgit:
+                _lwrite(os.path.join(dotgit, HEAD), '%s\n' %
+                        self.GetRevisionId())
+
+                cmd = ['read-tree', '--reset', '-u']
+                cmd.append('-v')
+                cmd.append(HEAD)
+                if GitCommand(self, cmd).Wait() != 0:
+                    raise GitError("cannot initialize work tree")
+
+                self._CopyAndLinkFiles()
+        except Exception:
+            if init_dotgit:
+                shutil.rmtree(dotgit)
+            raise
+
+    def _gitdir_path(self, path):
+        return os.path.realpath(os.path.join(self.gitdir, path))
+
+    def _revlist(self, *args, **kw):
+        a = []
+        a.extend(args)
+        a.append('--')
+        return self.work_git.rev_list(*a, **kw)
+
+    @property
+    def _allrefs(self):
+        return self.bare_ref.all
+
+    def _getLogs(self, rev1, rev2, oneline=False, color=True, pretty_format=None):
+        """Get logs between two revisions of this project."""
+        comp = '..'
+        if rev1:
+            revs = [rev1]
+            if rev2:
+                revs.extend([comp, rev2])
+            cmd = ['log', ''.join(revs)]
+            out = DiffColoring(self.config)
+            if out.is_on and color:
+                cmd.append('--color')
+            if pretty_format is not None:
+                cmd.append('--pretty=format:%s' % pretty_format)
+            if oneline:
+                cmd.append('--oneline')
+
+            try:
+                log = GitCommand(
+                    self, cmd, capture_stdout=True, capture_stderr=True)
+                if log.Wait() == 0:
+                    return log.stdout
+            except GitError:
+                # worktree may not exist if groups changed for example. In that case,
+                # try in gitdir instead.
+                if not os.path.exists(self.worktree):
+                    return self.bare_git.log(*cmd[1:])
+                else:
+                    raise
+        return None
+
+    def getAddedAndRemovedLogs(self, toProject, oneline=False, color=True,
+                               pretty_format=None):
+        """Get the list of logs from this revision to given revisionId"""
+        logs = {}
+        selfId = self.GetRevisionId(self._allrefs)
+        toId = toProject.GetRevisionId(toProject._allrefs)
+
+        logs['added'] = self._getLogs(selfId, toId, oneline=oneline, color=color,
+                                      pretty_format=pretty_format)
+        logs['removed'] = self._getLogs(toId, selfId, oneline=oneline, color=color,
+                                        pretty_format=pretty_format)
+        return logs
+
+    class _GitGetByExec(object):
+
+        def __init__(self, project, bare, gitdir):
+            self._project = project
+            self._bare = bare
+            self._gitdir = gitdir
+
+        def LsOthers(self):
+            p = GitCommand(self._project,
+                           ['ls-files',
+                            '-z',
+                            '--others',
+                            '--exclude-standard'],
+                           bare=False,
+                           gitdir=self._gitdir,
+                           capture_stdout=True,
+                           capture_stderr=True)
+            if p.Wait() == 0:
+                out = p.stdout
+                if out:
+                    # Backslash is not anomalous
+                    return out[:-1].split('\0')  # pylint: disable=W1401
+            return []
+
+        def DiffZ(self, name, *args):
+            cmd = [name]
+            cmd.append('-z')
+            cmd.extend(args)
+            p = GitCommand(self._project,
+                           cmd,
+                           gitdir=self._gitdir,
+                           bare=False,
+                           capture_stdout=True,
+                           capture_stderr=True)
+            try:
+                out = p.process.stdout.read()
+                r = {}
+                if out:
+                    out = iter(out[:-1].split('\0'))  # pylint: disable=W1401
+                    while out:
+                        try:
+                            info = next(out)
+                            path = next(out)
+                        except StopIteration:
+                            break
+
+                        class _Info(object):
+
+                            def __init__(self, path, omode, nmode, oid, nid, state):
+                                self.path = path
+                                self.src_path = None
+                                self.old_mode = omode
+                                self.new_mode = nmode
+                                self.old_id = oid
+                                self.new_id = nid
+
+                                if len(state) == 1:
+                                    self.status = state
+                                    self.level = None
+                                else:
+                                    self.status = state[:1]
+                                    self.level = state[1:]
+                                    while self.level.startswith('0'):
+                                        self.level = self.level[1:]
+
+                        info = info[1:].split(' ')
+                        info = _Info(path, *info)
+                        if info.status in ('R', 'C'):
+                            info.src_path = info.path
+                            info.path = next(out)
+                        r[info.path] = info
+                return r
+            finally:
+                p.Wait()
+
+        def GetHead(self):
+            if self._bare:
+                path = os.path.join(self._project.gitdir, HEAD)
+            else:
+                path = os.path.join(self._project.worktree, '.git', HEAD)
+            try:
+                fd = open(path, 'rb')
+            except IOError as e:
+                raise NoManifestException(path, str(e))
+            try:
+                line = fd.read()
+            finally:
+                fd.close()
+            try:
+                line = line.decode()
+            except AttributeError:
+                pass
+            if line.startswith('ref: '):
+                return line[5:-1]
+            return line[:-1]
+
+        def SetHead(self, ref, message=None):
+            cmdv = []
+            if message is not None:
+                cmdv.extend(['-m', message])
+            cmdv.append(HEAD)
+            cmdv.append(ref)
+            self.symbolic_ref(*cmdv)
+
+        def DetachHead(self, new, message=None):
+            cmdv = ['--no-deref']
+            if message is not None:
+                cmdv.extend(['-m', message])
+            cmdv.append(HEAD)
+            cmdv.append(new)
+            self.update_ref(*cmdv)
+
+        def UpdateRef(self, name, new, old=None,
+                      message=None,
+                      detach=False):
+            cmdv = []
+            if message is not None:
+                cmdv.extend(['-m', message])
+            if detach:
+                cmdv.append('--no-deref')
+            cmdv.append(name)
+            cmdv.append(new)
+            if old is not None:
+                cmdv.append(old)
+            self.update_ref(*cmdv)
+
+        def DeleteRef(self, name, old=None):
+            if not old:
+                old = self.rev_parse(name)
+            self.update_ref('-d', name, old)
+            self._project.bare_ref.deleted(name)
+
+        def rev_list(self, *args, **kw):
+            if 'format' in kw:
+                cmdv = ['log', '--pretty=format:%s' % kw['format']]
+            else:
+                cmdv = ['rev-list']
+            cmdv.extend(args)
+            p = GitCommand(self._project,
+                           cmdv,
+                           bare=self._bare,
+                           gitdir=self._gitdir,
+                           capture_stdout=True,
+                           capture_stderr=True)
+            r = []
+            for line in p.process.stdout:
+                if line[-1] == '\n':
+                    line = line[:-1]
+                r.append(line)
+            if p.Wait() != 0:
+                raise GitError('%s rev-list %s: %s' %
+                               (self._project.name, str(args), p.stderr))
+            return r
+
+        def __getattr__(self, name):
+            """Allow arbitrary git commands using pythonic syntax.
+
+            This allows you to do things like:
+              git_obj.rev_parse('HEAD')
+
+            Since we don't have a 'rev_parse' method defined, the __getattr__ will
+            run.  We'll replace the '_' with a '-' and try to run a git command.
+            Any other positional arguments will be passed to the git command, and the
+            following keyword arguments are supported:
+              config: An optional dict of git config options to be passed with '-c'.
+
+            Args:
+              name: The name of the git command to call.  Any '_' characters will
+                  be replaced with '-'.
+
+            Returns:
+              A callable object that will try to call git with the named command.
+            """
+            name = name.replace('_', '-')
+
+            def runner(*args, **kwargs):
+                cmdv = []
+                config = kwargs.pop('config', None)
+                for k in kwargs:
+                    raise TypeError('%s() got an unexpected keyword argument %r'
+                                    % (name, k))
+                if config is not None:
+                    if not git_require((1, 7, 2)):
+                        raise ValueError('cannot set config on command line for %s()'
+                                         % name)
+                    for k, v in config.items():
+                        cmdv.append('-c')
+                        cmdv.append('%s=%s' % (k, v))
+                cmdv.append(name)
+                cmdv.extend(args)
+                p = GitCommand(self._project,
+                               cmdv,
+                               bare=self._bare,
+                               gitdir=self._gitdir,
+                               capture_stdout=True,
+                               capture_stderr=True)
+                if p.Wait() != 0:
+                    raise GitError('%s %s: %s' %
+                                   (self._project.name, name, p.stderr))
+                r = p.stdout
+                try:
+                    r = r.decode('utf-8')
+                except AttributeError:
+                    pass
+                if r.endswith('\n') and r.index('\n') == len(r) - 1:
+                    return r[:-1]
+                return r
+            return runner
 
 
 class _PriorSyncFailedError(Exception):
 
-  def __str__(self):
-    return 'prior sync failed; rebase still in progress'
+    def __str__(self):
+        return 'prior sync failed; rebase still in progress'
 
 
 class _DirtyError(Exception):
 
-  def __str__(self):
-    return 'contains uncommitted changes'
+    def __str__(self):
+        return 'contains uncommitted changes'
 
 
 class _InfoMessage(object):
 
-  def __init__(self, project, text):
-    self.project = project
-    self.text = text
+    def __init__(self, project, text):
+        self.project = project
+        self.text = text
 
-  def Print(self, syncbuf):
-    syncbuf.out.info('%s/: %s', self.project.relpath, self.text)
-    syncbuf.out.nl()
+    def Print(self, syncbuf):
+        syncbuf.out.info('%s/: %s', self.project.relpath, self.text)
+        syncbuf.out.nl()
 
 
 class _Failure(object):
 
-  def __init__(self, project, why):
-    self.project = project
-    self.why = why
+    def __init__(self, project, why):
+        self.project = project
+        self.why = why
 
-  def Print(self, syncbuf):
-    syncbuf.out.fail('error: %s/: %s',
-                     self.project.relpath,
-                     str(self.why))
-    syncbuf.out.nl()
+    def Print(self, syncbuf):
+        syncbuf.out.fail('error: %s/: %s',
+                         self.project.relpath,
+                         str(self.why))
+        syncbuf.out.nl()
 
 
 class _Later(object):
 
-  def __init__(self, project, action):
-    self.project = project
-    self.action = action
+    def __init__(self, project, action):
+        self.project = project
+        self.action = action
 
-  def Run(self, syncbuf):
-    out = syncbuf.out
-    out.project('project %s/', self.project.relpath)
-    out.nl()
-    try:
-      self.action()
-      out.nl()
-      return True
-    except GitError:
-      out.nl()
-      return False
+    def Run(self, syncbuf):
+        out = syncbuf.out
+        out.project('project %s/', self.project.relpath)
+        out.nl()
+        try:
+            self.action()
+            out.nl()
+            return True
+        except GitError:
+            out.nl()
+            return False
 
 
 class _SyncColoring(Coloring):
 
-  def __init__(self, config):
-    Coloring.__init__(self, config, 'reposync')
-    self.project = self.printer('header', attr='bold')
-    self.info = self.printer('info')
-    self.fail = self.printer('fail', fg='red')
+    def __init__(self, config):
+        Coloring.__init__(self, config, 'reposync')
+        self.project = self.printer('header', attr='bold')
+        self.info = self.printer('info')
+        self.fail = self.printer('fail', fg='red')
 
 
 class SyncBuffer(object):
 
-  def __init__(self, config, detach_head=False):
-    self._messages = []
-    self._failures = []
-    self._later_queue1 = []
-    self._later_queue2 = []
-
-    self.out = _SyncColoring(config)
-    self.out.redirect(sys.stderr)
+    def __init__(self, config, detach_head=False):
+        self._messages = []
+        self._failures = []
+        self._later_queue1 = []
+        self._later_queue2 = []
 
-    self.detach_head = detach_head
-    self.clean = True
+        self.out = _SyncColoring(config)
+        self.out.redirect(sys.stderr)
 
-  def info(self, project, fmt, *args):
-    self._messages.append(_InfoMessage(project, fmt % args))
+        self.detach_head = detach_head
+        self.clean = True
 
-  def fail(self, project, err=None):
-    self._failures.append(_Failure(project, err))
-    self.clean = False
+    def info(self, project, fmt, *args):
+        self._messages.append(_InfoMessage(project, fmt % args))
 
-  def later1(self, project, what):
-    self._later_queue1.append(_Later(project, what))
-
-  def later2(self, project, what):
-    self._later_queue2.append(_Later(project, what))
-
-  def Finish(self):
-    self._PrintMessages()
-    self._RunLater()
-    self._PrintMessages()
-    return self.clean
-
-  def _RunLater(self):
-    for q in ['_later_queue1', '_later_queue2']:
-      if not self._RunQueue(q):
-        return
-
-  def _RunQueue(self, queue):
-    for m in getattr(self, queue):
-      if not m.Run(self):
+    def fail(self, project, err=None):
+        self._failures.append(_Failure(project, err))
         self.clean = False
-        return False
-    setattr(self, queue, [])
-    return True
 
-  def _PrintMessages(self):
-    for m in self._messages:
-      m.Print(self)
-    for m in self._failures:
-      m.Print(self)
+    def later1(self, project, what):
+        self._later_queue1.append(_Later(project, what))
+
+    def later2(self, project, what):
+        self._later_queue2.append(_Later(project, what))
+
+    def Finish(self):
+        self._PrintMessages()
+        self._RunLater()
+        self._PrintMessages()
+        return self.clean
+
+    def _RunLater(self):
+        for q in ['_later_queue1', '_later_queue2']:
+            if not self._RunQueue(q):
+                return
+
+    def _RunQueue(self, queue):
+        for m in getattr(self, queue):
+            if not m.Run(self):
+                self.clean = False
+                return False
+        setattr(self, queue, [])
+        return True
+
+    def _PrintMessages(self):
+        for m in self._messages:
+            m.Print(self)
+        for m in self._failures:
+            m.Print(self)
 
-    self._messages = []
-    self._failures = []
+        self._messages = []
+        self._failures = []
 
 
 class MetaProject(Project):
 
-  """A special project housed under .repo.
-  """
-
-  def __init__(self, manifest, name, gitdir, worktree):
-    Project.__init__(self,
-                     manifest=manifest,
-                     name=name,
-                     gitdir=gitdir,
-                     objdir=gitdir,
-                     worktree=worktree,
-                     remote=RemoteSpec('origin'),
-                     relpath='.repo/%s' % name,
-                     revisionExpr='refs/heads/master',
-                     revisionId=None,
-                     groups=None)
-
-  def PreSync(self):
-    if self.Exists:
-      cb = self.CurrentBranch
-      if cb:
-        base = self.GetBranch(cb).merge
-        if base:
-          self.revisionExpr = base
-          self.revisionId = None
-
-  def MetaBranchSwitch(self):
-    """ Prepare MetaProject for manifest branch switch
+    """A special project housed under .repo.
     """
 
-    # detach and delete manifest branch, allowing a new
-    # branch to take over
-    syncbuf = SyncBuffer(self.config, detach_head=True)
-    self.Sync_LocalHalf(syncbuf)
-    syncbuf.Finish()
-
-    return GitCommand(self,
-                      ['update-ref', '-d', 'refs/heads/default'],
-                      capture_stdout=True,
-                      capture_stderr=True).Wait() == 0
-
-  @property
-  def LastFetch(self):
-    try:
-      fh = os.path.join(self.gitdir, 'FETCH_HEAD')
-      return os.path.getmtime(fh)
-    except OSError:
-      return 0
+    def __init__(self, manifest, name, gitdir, worktree):
+        Project.__init__(self,
+                         manifest=manifest,
+                         name=name,
+                         gitdir=gitdir,
+                         objdir=gitdir,
+                         worktree=worktree,
+                         remote=RemoteSpec('origin'),
+                         relpath='.repo/%s' % name,
+                         revisionExpr='refs/heads/master',
+                         revisionId=None,
+                         groups=None)
+
+    def PreSync(self):
+        if self.Exists:
+            cb = self.CurrentBranch
+            if cb:
+                base = self.GetBranch(cb).merge
+                if base:
+                    self.revisionExpr = base
+                    self.revisionId = None
+
+    def MetaBranchSwitch(self):
+        """ Prepare MetaProject for manifest branch switch
+        """
+
+        # detach and delete manifest branch, allowing a new
+        # branch to take over
+        syncbuf = SyncBuffer(self.config, detach_head=True)
+        self.Sync_LocalHalf(syncbuf)
+        syncbuf.Finish()
+
+        return GitCommand(self,
+                          ['update-ref', '-d', 'refs/heads/default'],
+                          capture_stdout=True,
+                          capture_stderr=True).Wait() == 0
+
+    @property
+    def LastFetch(self):
+        try:
+            fh = os.path.join(self.gitdir, 'FETCH_HEAD')
+            return os.path.getmtime(fh)
+        except OSError:
+            return 0
+
+    @property
+    def HasChanges(self):
+        """Has the remote received new commits not yet checked out?
+        """
+        if not self.remote or not self.revisionExpr:
+            return False
 
-  @property
-  def HasChanges(self):
-    """Has the remote received new commits not yet checked out?
-    """
-    if not self.remote or not self.revisionExpr:
-      return False
-
-    all_refs = self.bare_ref.all
-    revid = self.GetRevisionId(all_refs)
-    head = self.work_git.GetHead()
-    if head.startswith(R_HEADS):
-      try:
-        head = all_refs[head]
-      except KeyError:
-        head = None
-
-    if revid == head:
-      return False
-    elif self._revlist(not_rev(HEAD), revid):
-      return True
-    return False
+        all_refs = self.bare_ref.all
+        revid = self.GetRevisionId(all_refs)
+        head = self.work_git.GetHead()
+        if head.startswith(R_HEADS):
+            try:
+                head = all_refs[head]
+            except KeyError:
+                head = None
+
+        if revid == head:
+            return False
+        elif self._revlist(not_rev(HEAD), revid):
+            return True
+        return False
diff --git a/pyversion.py b/pyversion.py
index 5b348d9..df90be0 100644
--- a/pyversion.py
+++ b/pyversion.py
@@ -15,5 +15,6 @@
 
 import sys
 
+
 def is_python3():
-  return sys.version_info[0] == 3
+    return sys.version_info[0] == 3
diff --git a/subcmds/__init__.py b/subcmds/__init__.py
index 84efb4d..70bc4c5 100644
--- a/subcmds/__init__.py
+++ b/subcmds/__init__.py
@@ -19,31 +19,31 @@ all_commands = {}
 
 my_dir = os.path.dirname(__file__)
 for py in os.listdir(my_dir):
-  if py == '__init__.py':
-    continue
-
-  if py.endswith('.py'):
-    name = py[:-3]
-
-    clsn = name.capitalize()
-    while clsn.find('_') > 0:
-      h = clsn.index('_')
-      clsn = clsn[0:h] + clsn[h + 1:].capitalize()
-
-    mod = __import__(__name__,
-                     globals(),
-                     locals(),
-                     ['%s' % name])
-    mod = getattr(mod, name)
-    try:
-      cmd = getattr(mod, clsn)()
-    except AttributeError:
-      raise SyntaxError('%s/%s does not define class %s' % (
-                         __name__, py, clsn))
-
-    name = name.replace('_', '-')
-    cmd.NAME = name
-    all_commands[name] = cmd
+    if py == '__init__.py':
+        continue
+
+    if py.endswith('.py'):
+        name = py[:-3]
+
+        clsn = name.capitalize()
+        while clsn.find('_') > 0:
+            h = clsn.index('_')
+            clsn = clsn[0:h] + clsn[h + 1:].capitalize()
+
+        mod = __import__(__name__,
+                         globals(),
+                         locals(),
+                         ['%s' % name])
+        mod = getattr(mod, name)
+        try:
+            cmd = getattr(mod, clsn)()
+        except AttributeError:
+            raise SyntaxError('%s/%s does not define class %s' % (
+                               __name__, py, clsn))
+
+        name = name.replace('_', '-')
+        cmd.NAME = name
+        all_commands[name] = cmd
 
 if 'help' in all_commands:
-  all_commands['help'].commands = all_commands
+    all_commands['help'].commands = all_commands
diff --git a/subcmds/abandon.py b/subcmds/abandon.py
index 6f78da7..5d2048c 100644
--- a/subcmds/abandon.py
+++ b/subcmds/abandon.py
@@ -20,10 +20,11 @@ from collections import defaultdict
 from git_command import git
 from progress import Progress
 
+
 class Abandon(Command):
-  common = True
-  helpSummary = "Permanently abandon a development branch"
-  helpUsage = """
+    common = True
+    helpSummary = "Permanently abandon a development branch"
+    helpUsage = """
 %prog [--all | <branchname>] [<project>...]
 
 This subcommand permanently abandons a development branch by
@@ -31,68 +32,71 @@ deleting it (and all its history) from your local repository.
 
 It is equivalent to "git branch -D <branchname>".
 """
-  def _Options(self, p):
-    p.add_option('--all',
-                 dest='all', action='store_true',
-                 help='delete all branches in all projects')
 
-  def Execute(self, opt, args):
-    if not opt.all and not args:
-      self.Usage()
+    def _Options(self, p):
+        p.add_option('--all',
+                     dest='all', action='store_true',
+                     help='delete all branches in all projects')
+
+    def Execute(self, opt, args):
+        if not opt.all and not args:
+            self.Usage()
 
-    if not opt.all:
-      nb = args[0]
-      if not git.check_ref_format('heads/%s' % nb):
-        print("error: '%s' is not a valid name" % nb, file=sys.stderr)
-        sys.exit(1)
-    else:
-      args.insert(0,None)
-      nb = "'All local branches'"
+        if not opt.all:
+            nb = args[0]
+            if not git.check_ref_format('heads/%s' % nb):
+                print("error: '%s' is not a valid name" % nb, file=sys.stderr)
+                sys.exit(1)
+        else:
+            args.insert(0, None)
+            nb = "'All local branches'"
 
-    err = defaultdict(list)
-    success = defaultdict(list)
-    all_projects = self.GetProjects(args[1:])
+        err = defaultdict(list)
+        success = defaultdict(list)
+        all_projects = self.GetProjects(args[1:])
 
-    pm = Progress('Abandon %s' % nb, len(all_projects))
-    for project in all_projects:
-      pm.update()
+        pm = Progress('Abandon %s' % nb, len(all_projects))
+        for project in all_projects:
+            pm.update()
 
-      if opt.all:
-        branches = project.GetBranches().keys()
-      else:
-        branches = [nb]
+            if opt.all:
+                branches = project.GetBranches().keys()
+            else:
+                branches = [nb]
 
-      for name in branches:
-        status = project.AbandonBranch(name)
-        if status is not None:
-          if status:
-            success[name].append(project)
-          else:
-            err[name].append(project)
-    pm.end()
+            for name in branches:
+                status = project.AbandonBranch(name)
+                if status is not None:
+                    if status:
+                        success[name].append(project)
+                    else:
+                        err[name].append(project)
+        pm.end()
 
-    width = 25
-    for name in branches:
-      if width < len(name):
-        width = len(name)
+        width = 25
+        for name in branches:
+            if width < len(name):
+                width = len(name)
 
-    if err:
-      for br in err.keys():
-        err_msg = "error: cannot abandon %s" %br
-        print(err_msg, file=sys.stderr)
-        for proj in err[br]:
-          print(' '*len(err_msg) + " | %s" % p.relpath, file=sys.stderr)
-      sys.exit(1)
-    elif not success:
-      print('error: no project has local branch(es) : %s' % nb,
-            file=sys.stderr)
-      sys.exit(1)
-    else:
-      print('Abandoned branches:', file=sys.stderr)
-      for br in success.keys():
-        if len(all_projects) > 1 and len(all_projects) == len(success[br]):
-          result = "all project"
+        if err:
+            for br in err.keys():
+                err_msg = "error: cannot abandon %s" % br
+                print(err_msg, file=sys.stderr)
+                for proj in err[br]:
+                    print(' '*len(err_msg) + " | %s" %
+                          p.relpath, file=sys.stderr)
+            sys.exit(1)
+        elif not success:
+            print('error: no project has local branch(es) : %s' % nb,
+                  file=sys.stderr)
+            sys.exit(1)
         else:
-          result = "%s" % (
-            ('\n'+' '*width + '| ').join(p.relpath for p in success[br]))
-        print("%s%s| %s\n" % (br,' '*(width-len(br)), result),file=sys.stderr)
+            print('Abandoned branches:', file=sys.stderr)
+            for br in success.keys():
+                if len(all_projects) > 1 and len(all_projects) == len(success[br]):
+                    result = "all project"
+                else:
+                    result = "%s" % (
+                      ('\n'+' '*width + '| ').join(p.relpath for p in success[br]))
+                print("%s%s| %s\n" %
+                      (br, ' '*(width-len(br)), result), file=sys.stderr)
diff --git a/subcmds/branches.py b/subcmds/branches.py
index 2902684..b228b2a 100644
--- a/subcmds/branches.py
+++ b/subcmds/branches.py
@@ -18,51 +18,55 @@ import sys
 from color import Coloring
 from command import Command
 
+
 class BranchColoring(Coloring):
-  def __init__(self, config):
-    Coloring.__init__(self, config, 'branch')
-    self.current = self.printer('current', fg='green')
-    self.local   = self.printer('local')
-    self.notinproject = self.printer('notinproject', fg='red')
+
+    def __init__(self, config):
+        Coloring.__init__(self, config, 'branch')
+        self.current = self.printer('current', fg='green')
+        self.local = self.printer('local')
+        self.notinproject = self.printer('notinproject', fg='red')
+
 
 class BranchInfo(object):
-  def __init__(self, name):
-    self.name = name
-    self.current = 0
-    self.published = 0
-    self.published_equal = 0
-    self.projects = []
-
-  def add(self, b):
-    if b.current:
-      self.current += 1
-    if b.published:
-      self.published += 1
-    if b.revision == b.published:
-      self.published_equal += 1
-    self.projects.append(b)
-
-  @property
-  def IsCurrent(self):
-    return self.current > 0
-
-  @property
-  def IsSplitCurrent(self):
-    return self.current != 0 and self.current != len(self.projects)
-
-  @property
-  def IsPublished(self):
-    return self.published > 0
-
-  @property
-  def IsPublishedEqual(self):
-    return self.published_equal == len(self.projects)
+
+    def __init__(self, name):
+        self.name = name
+        self.current = 0
+        self.published = 0
+        self.published_equal = 0
+        self.projects = []
+
+    def add(self, b):
+        if b.current:
+            self.current += 1
+        if b.published:
+            self.published += 1
+        if b.revision == b.published:
+            self.published_equal += 1
+        self.projects.append(b)
+
+    @property
+    def IsCurrent(self):
+        return self.current > 0
+
+    @property
+    def IsSplitCurrent(self):
+        return self.current != 0 and self.current != len(self.projects)
+
+    @property
+    def IsPublished(self):
+        return self.published > 0
+
+    @property
+    def IsPublishedEqual(self):
+        return self.published_equal == len(self.projects)
 
 
 class Branches(Command):
-  common = True
-  helpSummary = "View current topic branches"
-  helpUsage = """
+    common = True
+    helpSummary = "View current topic branches"
+    helpUsage = """
 %prog [<project>...]
 
 Summarizes the currently available topic branches.
@@ -95,86 +99,86 @@ is shown, then the branch appears in all projects.
 
 """
 
-  def Execute(self, opt, args):
-    projects = self.GetProjects(args)
-    out = BranchColoring(self.manifest.manifestProject.config)
-    all_branches = {}
-    project_cnt = len(projects)
-
-    for project in projects:
-      for name, b in project.GetBranches().items():
-        b.project = project
-        if name not in all_branches:
-          all_branches[name] = BranchInfo(name)
-        all_branches[name].add(b)
-
-    names = list(sorted(all_branches))
-
-    if not names:
-      print('   (no branches)', file=sys.stderr)
-      return
-
-    width = 25
-    for name in names:
-      if width < len(name):
-        width = len(name)
-
-    for name in names:
-      i = all_branches[name]
-      in_cnt = len(i.projects)
-
-      if i.IsCurrent:
-        current = '*'
-        hdr = out.current
-      else:
-        current = ' '
-        hdr = out.local
-
-      if i.IsPublishedEqual:
-        published = 'P'
-      elif i.IsPublished:
-        published = 'p'
-      else:
-        published = ' '
-
-      hdr('%c%c %-*s' % (current, published, width, name))
-      out.write(' |')
-
-      if in_cnt < project_cnt:
-        fmt = out.write
-        paths = []
-        non_cur_paths = []
-        if i.IsSplitCurrent or (in_cnt < project_cnt - in_cnt):
-          in_type = 'in'
-          for b in i.projects:
-            if not i.IsSplitCurrent or b.current:
-              paths.append(b.project.relpath)
+    def Execute(self, opt, args):
+        projects = self.GetProjects(args)
+        out = BranchColoring(self.manifest.manifestProject.config)
+        all_branches = {}
+        project_cnt = len(projects)
+
+        for project in projects:
+            for name, b in project.GetBranches().items():
+                b.project = project
+                if name not in all_branches:
+                    all_branches[name] = BranchInfo(name)
+                all_branches[name].add(b)
+
+        names = list(sorted(all_branches))
+
+        if not names:
+            print('   (no branches)', file=sys.stderr)
+            return
+
+        width = 25
+        for name in names:
+            if width < len(name):
+                width = len(name)
+
+        for name in names:
+            i = all_branches[name]
+            in_cnt = len(i.projects)
+
+            if i.IsCurrent:
+                current = '*'
+                hdr = out.current
             else:
-              non_cur_paths.append(b.project.relpath)
-        else:
-          fmt = out.notinproject
-          in_type = 'not in'
-          have = set()
-          for b in i.projects:
-            have.add(b.project)
-          for p in projects:
-            if not p in have:
-              paths.append(p.relpath)
-
-        s = ' %s %s' % (in_type, ', '.join(paths))
-        if not i.IsSplitCurrent and (width + 7 + len(s) < 80):
-          fmt = out.current if i.IsCurrent else fmt
-          fmt(s)
-        else:
-          fmt(' %s:' % in_type)
-          fmt = out.current if i.IsCurrent else out.write
-          for p in paths:
-            out.nl()
-            fmt(width*' ' + '          %s' % p)
-          fmt = out.write
-          for p in non_cur_paths:
+                current = ' '
+                hdr = out.local
+
+            if i.IsPublishedEqual:
+                published = 'P'
+            elif i.IsPublished:
+                published = 'p'
+            else:
+                published = ' '
+
+            hdr('%c%c %-*s' % (current, published, width, name))
+            out.write(' |')
+
+            if in_cnt < project_cnt:
+                fmt = out.write
+                paths = []
+                non_cur_paths = []
+                if i.IsSplitCurrent or (in_cnt < project_cnt - in_cnt):
+                    in_type = 'in'
+                    for b in i.projects:
+                        if not i.IsSplitCurrent or b.current:
+                            paths.append(b.project.relpath)
+                        else:
+                            non_cur_paths.append(b.project.relpath)
+                else:
+                    fmt = out.notinproject
+                    in_type = 'not in'
+                    have = set()
+                    for b in i.projects:
+                        have.add(b.project)
+                    for p in projects:
+                        if not p in have:
+                            paths.append(p.relpath)
+
+                s = ' %s %s' % (in_type, ', '.join(paths))
+                if not i.IsSplitCurrent and (width + 7 + len(s) < 80):
+                    fmt = out.current if i.IsCurrent else fmt
+                    fmt(s)
+                else:
+                    fmt(' %s:' % in_type)
+                    fmt = out.current if i.IsCurrent else out.write
+                    for p in paths:
+                        out.nl()
+                        fmt(width*' ' + '          %s' % p)
+                    fmt = out.write
+                    for p in non_cur_paths:
+                        out.nl()
+                        fmt(width*' ' + '          %s' % p)
+            else:
+                out.write(' in all projects')
             out.nl()
-            fmt(width*' ' + '          %s' % p)
-      else:
-        out.write(' in all projects')
-      out.nl()
diff --git a/subcmds/checkout.py b/subcmds/checkout.py
index cbbca10..e70b0cd 100644
--- a/subcmds/checkout.py
+++ b/subcmds/checkout.py
@@ -18,13 +18,14 @@ import sys
 from command import Command
 from progress import Progress
 
+
 class Checkout(Command):
-  common = True
-  helpSummary = "Checkout a branch for development"
-  helpUsage = """
+    common = True
+    helpSummary = "Checkout a branch for development"
+    helpUsage = """
 %prog <branchname> [<project>...]
 """
-  helpDescription = """
+    helpDescription = """
 The '%prog' command checks out an existing branch that was previously
 created by 'repo start'.
 
@@ -33,32 +34,32 @@ The command is equivalent to:
   repo forall [<project>...] -c git checkout <branchname>
 """
 
-  def Execute(self, opt, args):
-    if not args:
-      self.Usage()
+    def Execute(self, opt, args):
+        if not args:
+            self.Usage()
 
-    nb = args[0]
-    err = []
-    success = []
-    all_projects = self.GetProjects(args[1:])
+        nb = args[0]
+        err = []
+        success = []
+        all_projects = self.GetProjects(args[1:])
 
-    pm = Progress('Checkout %s' % nb, len(all_projects))
-    for project in all_projects:
-      pm.update()
+        pm = Progress('Checkout %s' % nb, len(all_projects))
+        for project in all_projects:
+            pm.update()
 
-      status = project.CheckoutBranch(nb)
-      if status is not None:
-        if status:
-          success.append(project)
-        else:
-          err.append(project)
-    pm.end()
+            status = project.CheckoutBranch(nb)
+            if status is not None:
+                if status:
+                    success.append(project)
+                else:
+                    err.append(project)
+        pm.end()
 
-    if err:
-      for p in err:
-        print("error: %s/: cannot checkout %s" % (p.relpath, nb),
-              file=sys.stderr)
-      sys.exit(1)
-    elif not success:
-      print('error: no project has branch %s' % nb, file=sys.stderr)
-      sys.exit(1)
+        if err:
+            for p in err:
+                print("error: %s/: cannot checkout %s" % (p.relpath, nb),
+                      file=sys.stderr)
+            sys.exit(1)
+        elif not success:
+            print('error: no project has branch %s' % nb, file=sys.stderr)
+            sys.exit(1)
diff --git a/subcmds/cherry_pick.py b/subcmds/cherry_pick.py
index 1f7dffd..3c82c01 100644
--- a/subcmds/cherry_pick.py
+++ b/subcmds/cherry_pick.py
@@ -21,95 +21,96 @@ from git_command import GitCommand
 
 CHANGE_ID_RE = re.compile(r'^\s*Change-Id: I([0-9a-f]{40})\s*$')
 
+
 class CherryPick(Command):
-  common = True
-  helpSummary = "Cherry-pick a change."
-  helpUsage = """
+    common = True
+    helpSummary = "Cherry-pick a change."
+    helpUsage = """
 %prog <sha1>
 """
-  helpDescription = """
+    helpDescription = """
 '%prog' cherry-picks a change from one branch to another.
 The change id will be updated, and a reference to the old
 change id will be added.
 """
 
-  def _Options(self, p):
-    pass
-
-  def Execute(self, opt, args):
-    if len(args) != 1:
-      self.Usage()
-
-    reference = args[0]
-
-    p = GitCommand(None,
-                   ['rev-parse', '--verify', reference],
-                   capture_stdout = True,
-                   capture_stderr = True)
-    if p.Wait() != 0:
-      print(p.stderr, file=sys.stderr)
-      sys.exit(1)
-    sha1 = p.stdout.strip()
-
-    p = GitCommand(None, ['cat-file', 'commit', sha1], capture_stdout=True)
-    if p.Wait() != 0:
-      print("error: Failed to retrieve old commit message", file=sys.stderr)
-      sys.exit(1)
-    old_msg = self._StripHeader(p.stdout)
-
-    p = GitCommand(None,
-                   ['cherry-pick', sha1],
-                   capture_stdout = True,
-                   capture_stderr = True)
-    status = p.Wait()
-
-    print(p.stdout, file=sys.stdout)
-    print(p.stderr, file=sys.stderr)
-
-    if status == 0:
-      # The cherry-pick was applied correctly. We just need to edit the
-      # commit message.
-      new_msg = self._Reformat(old_msg, sha1)
-
-      p = GitCommand(None, ['commit', '--amend', '-F', '-'],
-                     provide_stdin = True,
-                     capture_stdout = True,
-                     capture_stderr = True)
-      p.stdin.write(new_msg)
-      p.stdin.close()
-      if p.Wait() != 0:
-        print("error: Failed to update commit message", file=sys.stderr)
-        sys.exit(1)
-
-    else:
-      print('NOTE: When committing (please see above) and editing the commit '
-            'message, please remove the old Change-Id-line and add:')
-      print(self._GetReference(sha1), file=sys.stderr)
-      print(file=sys.stderr)
-
-  def _IsChangeId(self, line):
-    return CHANGE_ID_RE.match(line)
-
-  def _GetReference(self, sha1):
-    return "(cherry picked from commit %s)" % sha1
-
-  def _StripHeader(self, commit_msg):
-    lines = commit_msg.splitlines()
-    return "\n".join(lines[lines.index("")+1:])
-
-  def _Reformat(self, old_msg, sha1):
-    new_msg = []
-
-    for line in old_msg.splitlines():
-      if not self._IsChangeId(line):
-        new_msg.append(line)
-
-    # Add a blank line between the message and the change id/reference
-    try:
-      if new_msg[-1].strip() != "":
-        new_msg.append("")
-    except IndexError:
-      pass
-
-    new_msg.append(self._GetReference(sha1))
-    return "\n".join(new_msg)
+    def _Options(self, p):
+        pass
+
+    def Execute(self, opt, args):
+        if len(args) != 1:
+            self.Usage()
+
+        reference = args[0]
+
+        p = GitCommand(None,
+                       ['rev-parse', '--verify', reference],
+                       capture_stdout=True,
+                       capture_stderr=True)
+        if p.Wait() != 0:
+            print(p.stderr, file=sys.stderr)
+            sys.exit(1)
+        sha1 = p.stdout.strip()
+
+        p = GitCommand(None, ['cat-file', 'commit', sha1], capture_stdout=True)
+        if p.Wait() != 0:
+            print("error: Failed to retrieve old commit message", file=sys.stderr)
+            sys.exit(1)
+        old_msg = self._StripHeader(p.stdout)
+
+        p = GitCommand(None,
+                       ['cherry-pick', sha1],
+                       capture_stdout=True,
+                       capture_stderr=True)
+        status = p.Wait()
+
+        print(p.stdout, file=sys.stdout)
+        print(p.stderr, file=sys.stderr)
+
+        if status == 0:
+            # The cherry-pick was applied correctly. We just need to edit the
+            # commit message.
+            new_msg = self._Reformat(old_msg, sha1)
+
+            p = GitCommand(None, ['commit', '--amend', '-F', '-'],
+                           provide_stdin=True,
+                           capture_stdout=True,
+                           capture_stderr=True)
+            p.stdin.write(new_msg)
+            p.stdin.close()
+            if p.Wait() != 0:
+                print("error: Failed to update commit message", file=sys.stderr)
+                sys.exit(1)
+
+        else:
+            print('NOTE: When committing (please see above) and editing the commit '
+                  'message, please remove the old Change-Id-line and add:')
+            print(self._GetReference(sha1), file=sys.stderr)
+            print(file=sys.stderr)
+
+    def _IsChangeId(self, line):
+        return CHANGE_ID_RE.match(line)
+
+    def _GetReference(self, sha1):
+        return "(cherry picked from commit %s)" % sha1
+
+    def _StripHeader(self, commit_msg):
+        lines = commit_msg.splitlines()
+        return "\n".join(lines[lines.index("")+1:])
+
+    def _Reformat(self, old_msg, sha1):
+        new_msg = []
+
+        for line in old_msg.splitlines():
+            if not self._IsChangeId(line):
+                new_msg.append(line)
+
+        # Add a blank line between the message and the change id/reference
+        try:
+            if new_msg[-1].strip() != "":
+                new_msg.append("")
+        except IndexError:
+            pass
+
+        new_msg.append(self._GetReference(sha1))
+        return "\n".join(new_msg)
diff --git a/subcmds/diff.py b/subcmds/diff.py
index f233f69..acbd9e6 100644
--- a/subcmds/diff.py
+++ b/subcmds/diff.py
@@ -15,10 +15,11 @@
 
 from command import PagedCommand
 
+
 class Diff(PagedCommand):
-  common = True
-  helpSummary = "Show changes between commit and working tree"
-  helpUsage = """
+    common = True
+    helpSummary = "Show changes between commit and working tree"
+    helpUsage = """
 %prog [<project>...]
 
 The -u option causes '%prog' to generate diff output with file paths
@@ -26,15 +27,15 @@ relative to the repository root, so the output can be applied
 to the Unix 'patch' command.
 """
 
-  def _Options(self, p):
-    def cmd(option, opt_str, value, parser):
-      setattr(parser.values, option.dest, list(parser.rargs))
-      while parser.rargs:
-        del parser.rargs[0]
-    p.add_option('-u', '--absolute',
-                 dest='absolute', action='store_true',
-                 help='Paths are relative to the repository root')
+    def _Options(self, p):
+        def cmd(option, opt_str, value, parser):
+            setattr(parser.values, option.dest, list(parser.rargs))
+            while parser.rargs:
+                del parser.rargs[0]
+        p.add_option('-u', '--absolute',
+                     dest='absolute', action='store_true',
+                     help='Paths are relative to the repository root')
 
-  def Execute(self, opt, args):
-    for project in self.GetProjects(args):
-      project.PrintWorkTreeDiff(opt.absolute)
+    def Execute(self, opt, args):
+        for project in self.GetProjects(args):
+            project.PrintWorkTreeDiff(opt.absolute)
diff --git a/subcmds/diffmanifests.py b/subcmds/diffmanifests.py
index 751a202..fe6895a 100644
--- a/subcmds/diffmanifests.py
+++ b/subcmds/diffmanifests.py
@@ -17,24 +17,27 @@ from color import Coloring
 from command import PagedCommand
 from manifest_xml import XmlManifest
 
+
 class _Coloring(Coloring):
-  def __init__(self, config):
-    Coloring.__init__(self, config, "status")
+
+    def __init__(self, config):
+        Coloring.__init__(self, config, "status")
+
 
 class Diffmanifests(PagedCommand):
-  """ A command to see logs in projects represented by manifests
+    """ A command to see logs in projects represented by manifests
 
-  This is used to see deeper differences between manifests. Where a simple
-  diff would only show a diff of sha1s for example, this command will display
-  the logs of the project between both sha1s, allowing user to see diff at a
-  deeper level.
-  """
+    This is used to see deeper differences between manifests. Where a simple
+    diff would only show a diff of sha1s for example, this command will display
+    the logs of the project between both sha1s, allowing user to see diff at a
+    deeper level.
+    """
 
-  common = True
-  helpSummary = "Manifest diff utility"
-  helpUsage = """%prog manifest1.xml [manifest2.xml] [options]"""
+    common = True
+    helpSummary = "Manifest diff utility"
+    helpUsage = """%prog manifest1.xml [manifest2.xml] [options]"""
 
-  helpDescription = """
+    helpDescription = """
 The %prog command shows differences between project revisions of manifest1 and
 manifest2. if manifest2 is not specified, current manifest.xml will be used
 instead. Both absolute and relative paths may be used for manifests. Relative
@@ -64,141 +67,145 @@ synced and their revisions won't be found.
 
 """
 
-  def _Options(self, p):
-    p.add_option('--raw',
-                 dest='raw', action='store_true',
-                 help='Display raw diff.')
-    p.add_option('--no-color',
-                 dest='color', action='store_false', default=True,
-                 help='does not display the diff in color.')
-    p.add_option('--pretty-format',
-                 dest='pretty_format', action='store',
-                 metavar='<FORMAT>',
-                 help='print the log using a custom git pretty format string')
-
-  def _printRawDiff(self, diff):
-    for project in diff['added']:
-      self.printText("A %s %s" % (project.relpath, project.revisionExpr))
-      self.out.nl()
-
-    for project in diff['removed']:
-      self.printText("R %s %s" % (project.relpath, project.revisionExpr))
-      self.out.nl()
-
-    for project, otherProject in diff['changed']:
-      self.printText("C %s %s %s" % (project.relpath, project.revisionExpr,
-                                     otherProject.revisionExpr))
-      self.out.nl()
-      self._printLogs(project, otherProject, raw=True, color=False)
-
-    for project, otherProject in diff['unreachable']:
-      self.printText("U %s %s %s" % (project.relpath, project.revisionExpr,
-                                     otherProject.revisionExpr))
-      self.out.nl()
-
-  def _printDiff(self, diff, color=True, pretty_format=None):
-    if diff['added']:
-      self.out.nl()
-      self.printText('added projects : \n')
-      self.out.nl()
-      for project in diff['added']:
-        self.printProject('\t%s' % (project.relpath))
-        self.printText(' at revision ')
-        self.printRevision(project.revisionExpr)
-        self.out.nl()
-
-    if diff['removed']:
-      self.out.nl()
-      self.printText('removed projects : \n')
-      self.out.nl()
-      for project in diff['removed']:
-        self.printProject('\t%s' % (project.relpath))
-        self.printText(' at revision ')
-        self.printRevision(project.revisionExpr)
-        self.out.nl()
-
-    if diff['changed']:
-      self.out.nl()
-      self.printText('changed projects : \n')
-      self.out.nl()
-      for project, otherProject in diff['changed']:
-        self.printProject('\t%s' % (project.relpath))
-        self.printText(' changed from ')
-        self.printRevision(project.revisionExpr)
-        self.printText(' to ')
-        self.printRevision(otherProject.revisionExpr)
-        self.out.nl()
-        self._printLogs(project, otherProject, raw=False, color=color,
-                        pretty_format=pretty_format)
-        self.out.nl()
-
-    if diff['unreachable']:
-      self.out.nl()
-      self.printText('projects with unreachable revisions : \n')
-      self.out.nl()
-      for project, otherProject in diff['unreachable']:
-        self.printProject('\t%s ' % (project.relpath))
-        self.printRevision(project.revisionExpr)
-        self.printText(' or ')
-        self.printRevision(otherProject.revisionExpr)
-        self.printText(' not found')
-        self.out.nl()
-
-  def _printLogs(self, project, otherProject, raw=False, color=True,
-                 pretty_format=None):
-
-    logs = project.getAddedAndRemovedLogs(otherProject,
-                                          oneline=(pretty_format is None),
-                                          color=color,
-                                          pretty_format=pretty_format)
-    if logs['removed']:
-      removedLogs = logs['removed'].split('\n')
-      for log in removedLogs:
-        if log.strip():
-          if raw:
-            self.printText(' R ' + log)
+    def _Options(self, p):
+        p.add_option('--raw',
+                     dest='raw', action='store_true',
+                     help='Display raw diff.')
+        p.add_option('--no-color',
+                     dest='color', action='store_false', default=True,
+                     help='does not display the diff in color.')
+        p.add_option('--pretty-format',
+                     dest='pretty_format', action='store',
+                     metavar='<FORMAT>',
+                     help='print the log using a custom git pretty format string')
+
+    def _printRawDiff(self, diff):
+        for project in diff['added']:
+            self.printText("A %s %s" % (project.relpath, project.revisionExpr))
+            self.out.nl()
+
+        for project in diff['removed']:
+            self.printText("R %s %s" % (project.relpath, project.revisionExpr))
+            self.out.nl()
+
+        for project, otherProject in diff['changed']:
+            self.printText("C %s %s %s" % (project.relpath, project.revisionExpr,
+           