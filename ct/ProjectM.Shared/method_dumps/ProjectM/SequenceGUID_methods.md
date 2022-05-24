Type: SequenceGUID


	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceGUID
	System.Void .ctor(System.Int32 guidHash)
		this.GuidHash = guidHash
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceGUID
	System.Boolean IsEmpty()
		System.Boolean local1 = constant1 == 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceGUID
	static ProjectM.SequenceGUID get_Empty()
		ulong local0 = 0
		return local0



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceGUID
	System.Boolean Equals(ProjectM.SequenceGUID other)
		System.Boolean local2 = other == constant1
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceGUID
	static System.Boolean op_Inequality(ProjectM.SequenceGUID guid1, ProjectM.SequenceGUID guid2)
		System.Boolean local2 = guid2 != guid1
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceGUID
	static System.Boolean op_Equality(ProjectM.SequenceGUID guid1, ProjectM.SequenceGUID guid2)
		System.Boolean local2 = guid2 == guid1
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceGUID
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        System.Boolean local3 = "{il2cpp field on {'constant9' (constant value of type Cpp2IL.Core.Analysis.ResultModels.LocalPointer)}, offset 0x0}" == constant10
		        return local3
		    endif
            
		    ulong local4 = 0
		    return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceGUID
	System.Int32 GetHashCode()

		ProjectM.PrefabGUID prefabGUID = this.ToPrefabGUID()
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.SequenceGUID
	ProjectM.PrefabGUID ToPrefabGUID()
		return constant1


