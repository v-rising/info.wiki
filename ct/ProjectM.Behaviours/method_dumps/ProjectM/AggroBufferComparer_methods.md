Type: AggroBufferComparer


	Generated Pseudocode:

	Declaring Type: ProjectM.AggroBufferComparer
	System.Int32 Compare(ProjectM.AggroBuffer a, ProjectM.AggroBuffer b)
		ulong local3 = 0

		System.Single value = b.Value

		System.Single value2 = a.Value

		System.Int32 int32 = .CompareTo(value2) //(Single value)
		return int32


