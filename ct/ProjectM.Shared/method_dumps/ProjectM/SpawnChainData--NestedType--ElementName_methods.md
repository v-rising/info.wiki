Type: ElementName


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/ElementName
	static System.Int32 get_MaxLength()
		ulong local0 = 0

		System.Int32 uTF8MaxLengthInBytes = Unity.Collections.FixedString32.UTF8MaxLengthInBytes
		return uTF8MaxLengthInBytes



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/ElementName
	System.Void .ctor(System.String actualName)
		ulong local2 = 0

		..ctor(actualName) //(String source)
		this.ActualName = local2
		this. = local2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/ElementName
	System.Boolean Equals(ProjectM.SpawnChainData/ElementName other)
		  = other.

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/ElementName
	System.Int32 GetHashCode()

		System.Int32 hashCode = this.GetHashCode()
		return hashCode



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/ElementName
	System.String ToString()

		System.String string = this.ToString()
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/ElementName
	System.Boolean Equals(System.Object obj)
		  = this.

		System.Boolean boolean = Equality.StandardEquals<ProjectM.SpawnChainData/ElementName>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/ElementName
	static System.Boolean TryConvert(ProjectM.SpawnChainAssetElement element, ProjectM.SpawnChainData/ElementName& convertedName)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(element, local3) //(Object x, Object y)

		if (boolean == False)
		    System.String elementId = element.ElementId

		    if (elementId != 0)
		        ulong local6 = 0
		        System.Int32 m_stringLength = elementId.m_stringLength

		        System.Int32 uTF8MaxLengthInBytes = Unity.Collections.FixedString32.UTF8MaxLengthInBytes
		        System.String elementId2 = element.ElementId
		        ulong local10 = 0

		        ..ctor(elementId2) //(String source)
		        convertedName.ActualName = local10
		        convertedName. = local10
		        return True
		    endif
            
		    ulong local12 = 0
		    convertedName.ActualName = local12
		    convertedName. = local12
		    convertedName. = local12
		    convertedName. = local12
		    return local12
		    throw new System.NullReferenceException()


