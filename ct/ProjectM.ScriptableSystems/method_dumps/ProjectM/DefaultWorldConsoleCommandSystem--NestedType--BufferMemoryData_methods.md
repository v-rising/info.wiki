Type: BufferMemoryData


	Generated Pseudocode:

	Declaring Type: ProjectM.DefaultWorldConsoleCommandSystem/BufferMemoryData
	System.Int32 CompareTo(ProjectM.DefaultWorldConsoleCommandSystem/BufferMemoryData other)
		System.UInt64 elementTotalSize = this.ElementTotalSize

		System.Int32 int32 = .CompareTo(elementTotalSize) //(UInt64 value)

		if (int32 == 0)
		    System.String bufferTypeFullName = this.BufferTypeFullName

		    System.Int32 int322 = bufferTypeFullName.CompareTo()
		endif
        
		return int32
		throw new System.NullReferenceException()


