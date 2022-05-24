Type: PanicEntitiesToSerializeBuffer


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PanicEntitiesToSerializeBuffer
	System.Int32 CompareTo(ProjectM.Network.PanicEntitiesToSerializeBuffer other)
		System.Single panic = this.Panic

		System.Int32 int32 = .CompareTo(panic) //(Single value)

		if (int32 == 0)
		    System.Int32 attachedDepth = other.AttachedDepth

		    System.Int32 int322 = .CompareTo(attachedDepth) //(Int32 value)
		endif
        
		return int32


