Type: HybridRendererAndDataIndex


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex
	System.Int32 CompareTo(ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex other)

		System.Int32 instanceID = .GetInstanceID()

		System.Int32 instanceID2 = .GetInstanceID()

		System.Int32 int32 = .CompareTo(instanceID2) //(Int32 value)

		if (int32 == 0)

		    System.Int32 int322 = .CompareTo(instanceID2) //(Int32 value)
		endif
        
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex
	System.String ToString()
		System.Int32 dataIndex = this.DataIndex
		System.Int32 importance = this.Importance

		System.String string = System.String.Format()
		return string


