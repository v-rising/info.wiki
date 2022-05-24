Type: PrefabGUID


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGUID
	System.Void .ctor(System.Int32 guidHash)
		this.GuidHash = guidHash
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGUID
	System.Boolean IsEmpty()
		System.Boolean local1 = constant1 == 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGUID
	System.Boolean HasValue()
		System.Boolean local1 = constant1 != 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGUID
	static ProjectM.PrefabGUID get_Empty()
		ulong local0 = 0
		return local0



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGUID
	static ProjectM.PrefabGUID FromGuidString(System.String assetGuid)

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(assetGuid) //(String value)

		if (isNullOrEmpty != False)
		    ulong local3 = 0
		    return local3
		endif
        

		System.Int32 hashCode = assetGuid.GetHashCode()
		return hashCode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGUID
	System.Boolean Equals(ProjectM.PrefabGUID other)
		System.Boolean local2 = other == constant1
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGUID
	static System.Boolean op_Inequality(ProjectM.PrefabGUID guid1, ProjectM.PrefabGUID guid2)
		System.Boolean local2 = guid2 != guid1
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGUID
	static System.Boolean op_Equality(ProjectM.PrefabGUID guid1, ProjectM.PrefabGUID guid2)
		System.Boolean local2 = guid2 == guid1
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGUID
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        System.Boolean local3 = "{il2cpp field on {'constant9' (constant value of type Cpp2IL.Core.Analysis.ResultModels.LocalPointer)}, offset 0x0}" == constant10
		        return local3
		    endif
            
		    ulong local4 = 0
		    return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGUID
	System.Int32 GetHashCode()

		System.Int32 int1Value = base.Int1Value
		return int1Value



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGUID
	System.String ToString()

		System.String string = System.String.Format()
		return string


