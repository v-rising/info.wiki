Type: TransitionId


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/TransitionId
	static System.Int32 get_MaxLength()
		ulong local0 = 0

		System.Int32 uTF8MaxLengthInBytes = Unity.Collections.FixedString32.UTF8MaxLengthInBytes
		return uTF8MaxLengthInBytes



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/TransitionId
	System.Void .ctor(System.String transitionId)
		ulong local2 = 0

		..ctor(transitionId) //(String source)
		this.ActualId = local2
		this. = local2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/TransitionId
	System.Void .ctor(Unity.Collections.FixedString32 transitionId)
		  = transitionId.
		this.ActualId = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/TransitionId
	System.Boolean Equals(ProjectM.SpawnChainData/TransitionId other)
		  = other.

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/TransitionId
	System.Int32 GetHashCode()

		System.Int32 hashCode = this.GetHashCode()
		return hashCode



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/TransitionId
	System.String ToString()

		System.String string = this.ToString()
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/TransitionId
	System.Boolean Equals(System.Object obj)
		  = this.

		System.Boolean boolean = Equality.StandardEquals<ProjectM.SpawnChainData/TransitionId>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnChainData/TransitionId
	static System.Boolean TryConvert(ProjectM.SpawnChainTransitionId transitionId, ProjectM.SpawnChainData/TransitionId& convertedId)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transitionId, local3) //(Object x, Object y)

		if (boolean == False)
		    System.String string = transitionId.Id

		    if (string != 0)
		        ulong local6 = 0
		        System.Int32 m_stringLength = string.m_stringLength

		        System.Int32 uTF8MaxLengthInBytes = Unity.Collections.FixedString32.UTF8MaxLengthInBytes
		        System.String string2 = transitionId.Id
		        ulong local10 = 0

		        ..ctor(string2) //(String source)
		        convertedId.ActualId = local10
		        convertedId. = local10
		        return True
		    endif
            
		    ulong local12 = 0
		    convertedId.ActualId = local12
		    convertedId. = local12
		    convertedId. = local12
		    convertedId. = local12
		    return local12
		    throw new System.NullReferenceException()


