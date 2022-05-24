Type: PersistenceCompatibilityResult


	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityResult
	System.Boolean get_IsCompatible()
		System.Collections.Generic.List`1<System.String> issues = this.Issues
		System.Boolean local2 =  == 0
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityResult
	System.Void CompatibilityIssue(System.String issue)
		System.Collections.Generic.List`1<System.String> issues = this.Issues

		issues.Add(issue) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityResult
	System.Void .ctor()
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		this.Issues = list

		base..ctor()
		return


