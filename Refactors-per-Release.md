Turns out I have no idea which refactorings have landed in which releases, trying to create a table...

| component | gaprindashvili | hammer | ivanchuk | jansa | kasparov/master | PR |
|-|-|-|-|-|-|-|
| Expression Editor | old | old | old | old | **old** | ? |
| GTL | ? | angular | angular | angular | **angular** | ? |
| Menu | rails | rails | rails | react | react | [#5854](https://github.com/ManageIQ/manageiq-ui-classic/pull/5854) (+[#6197](https://github.com/ManageIQ/manageiq-ui-classic/pull/6197) & [#6463](https://github.com/ManageIQ/manageiq-ui-classic/pull/6463)) |
| Notifications | ? | angular | angular | react | react | [#6644](https://github.com/ManageIQ/manageiq-ui-classic/pull/6644) |
| Provider forms | angular | angular | angular | angular | angular/ddf | [cloud #6698](https://github.com/ManageIQ/manageiq-ui-classic/pull/6698) |
| Tagging | rails | rails | react | react | react | [#3570](https://github.com/ManageIQ/manageiq-ui-classic/pull/3570) |
| Textual summaries | rails | react | react | react | react | [#3420](https://github.com/ManageIQ/manageiq-ui-classic/pull/3420) |
| Toolbars | angular | angular | angular | react | react | [#5997](https://github.com/ManageIQ/manageiq-ui-classic/pull/5997) (angular since euwe [core#9753](https://github.com/ManageIQ/manageiq/pull/9753)) |
| Trees - explorer | [angular](https://github.com/ManageIQ/manageiq-ui-classic/pull/1989) | angular | angular | angular | **angular** | [issue#5178](https://github.com/ManageIQ/manageiq-ui-classic/issues/5178) |
| Trees - forms | [bootstrap-treeview](https://github.com/ManageIQ/manageiq/pull/10767) | bootstrap-treeview | bootstrap-treeview | bootstrap-treeview | react\* | [#6413](https://github.com/ManageIQ/manageiq-ui-classic/pull/6413) (\* [issue for the rest](https://github.com/ManageIQ/manageiq-ui-classic/issues/5178) |
| packages | ? (bower) | npm done, external via asset pipeline | most external via webpack | **most** external via webpack (patternfly and what?) | [#5679](https://github.com/ManageIQ/manageiq-ui-classic/pull/5679) | (too many) |
