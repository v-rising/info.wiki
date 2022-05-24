Type: PriorityEntitiesToSerializeBuffer


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PriorityEntitiesToSerializeBuffer
	System.Int32 CompareTo(ProjectM.Network.PriorityEntitiesToSerializeBuffer other)
		System.Single priority = this.Priority

		System.Int32 int32 = .CompareTo(priority) //(Single value)

		if (int32 == 0)
		    System.Int32 attachedDepth = other.AttachedDepth

		    System.Int32 int322 = .CompareTo(attachedDepth) //(Int32 value)
		endif
        
		return int32


