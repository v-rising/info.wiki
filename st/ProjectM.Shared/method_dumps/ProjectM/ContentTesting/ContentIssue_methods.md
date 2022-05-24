Type: ContentIssue


	Generated Pseudocode:

	Declaring Type: ProjectM.ContentTesting.ContentIssue
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentHotfix> list = new System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentHotfix>()

		list..ctor()
		this.Hotfixes = list
		System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> list2 = new System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>()

		list2..ctor()
		this.SubIssues = list2

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ContentTesting.ContentIssue
	static ProjectM.ContentTesting.ContentIssue CreateError(ProjectM.ContentTesting.IssueCategory category, System.String title, UnityEngine.Object asset)

		ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateIssue(category, 2, title, asset) //(IssueCategory category, IssueSeverity severity, String title, Object asset)
		return contentIssue



	Generated Pseudocode:

	Declaring Type: ProjectM.ContentTesting.ContentIssue
	static ProjectM.ContentTesting.ContentIssue CreateWarning(ProjectM.ContentTesting.IssueCategory category, System.String title, UnityEngine.Object asset)

		ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateIssue(category, 1, title, asset) //(IssueCategory category, IssueSeverity severity, String title, Object asset)
		return contentIssue



	Generated Pseudocode:

	Declaring Type: ProjectM.ContentTesting.ContentIssue
	static ProjectM.ContentTesting.ContentIssue CreateIssue(ProjectM.ContentTesting.IssueCategory category, ProjectM.ContentTesting.IssueSeverity severity, System.String title, UnityEngine.Object asset)
		System.Int32 local4 = severity.value__
		System.Int32 local5 = category.value__
		ProjectM.ContentTesting.ContentIssue contentIssue = new ProjectM.ContentTesting.ContentIssue()
		System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentHotfix> list = new System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentHotfix>()

		list..ctor()
		contentIssue.Hotfixes = list
		System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> list2 = new System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>()

		list2..ctor()
		contentIssue.SubIssues = list2
		ulong local9 = 0

		contentIssue.FieldGetter(local9, title, asset) //(String typeName, String fieldName, Object& val)
		contentIssue.Title = title
		contentIssue.Asset = asset
		contentIssue.Category = local5
		contentIssue.Severity = local4
		return contentIssue



	Generated Pseudocode:

	Declaring Type: ProjectM.ContentTesting.ContentIssue
	ProjectM.ContentTesting.ContentIssue SubIssue(System.String title, UnityEngine.Object asset)
		ProjectM.ContentTesting.IssueCategory category = this.Category

		ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateIssue(category, 2, title, asset) //(IssueCategory category, IssueSeverity severity, String title, Object asset)
		System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> subIssues = this.SubIssues

		subIssues.Add(contentIssue) //(T item)
		return contentIssue
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ContentTesting.ContentIssue
	System.Void AddHotfix(System.String hotFixTitle, System.Action action)
		ProjectM.ContentTesting.ContentHotfix contentHotfix = new ProjectM.ContentTesting.ContentHotfix()

		contentHotfix..ctor()
		contentHotfix.Title = hotFixTitle
		contentHotfix.RunAction = action
		System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentHotfix> hotfixes = this.Hotfixes

		hotfixes.Add(contentHotfix) //(T item)
		return
		throw new System.NullReferenceException()


