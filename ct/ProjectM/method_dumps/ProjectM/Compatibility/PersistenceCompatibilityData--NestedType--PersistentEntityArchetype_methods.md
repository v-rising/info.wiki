Type: PersistentEntityArchetype


	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype
	System.String GetName()
		return "EntityArchetype"



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype
	System.Void CanLoadSaveFrom(ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype previousVersion, ProjectM.Compatibility.PersistenceCompatibilityChecker checker)

		System.Boolean boolean = ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype.ArraysEqual<System.String>()

		if (boolean == False)
		    System.Int32 2 = 2

		    checker.CompatibilityIssue(2, "Archetype changed for Non-persistent components") //(PersistenceIssueType persistenceIssueType, String issue)
		endif
        
		System.String[] persistentComponents = this.PersistentComponents

		System.Boolean boolean2 = ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype.ArraysEqual<System.String>()

		if (boolean2 != False)
            goto INSN_18202AA29
        endif
		System.Int32 2 = 2

		checker.CompatibilityIssue(2, "Archetype changed for Persistent components") //(PersistenceIssueType persistenceIssueType, String issue)

		INSN_18202AA29:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype
	System.Boolean Equals(ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype other)

		System.Boolean boolean = ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype.ArraysEqual<System.String>()

		if (boolean != False)
		    System.String[] persistentComponents = this.PersistentComponents

		    System.Boolean boolean2 = ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype.ArraysEqual<System.String>()

		    if (boolean2 != False)
		        return True
		    endif
            
		    ulong local5 = 0
		    return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype
	static System.Boolean ArraysEqual(T[] mine, T[] other)

		if (mine != other)

		    if (mine != 0)

		        if (other != 0)

		            [instruction error - managed method being called is null]
		            return 
		        endif
                
		        ulong local2 = 0
		        return local2
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype
	System.Boolean Equals(System.Object obj)

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityData/PersistentEntityArchetype
	System.Int32 GetHashCode()
		System.String[] persistentComponents = this.PersistentComponents
		System.Int64 local2 = persistentComponents * 31
		 += local2
		return 


