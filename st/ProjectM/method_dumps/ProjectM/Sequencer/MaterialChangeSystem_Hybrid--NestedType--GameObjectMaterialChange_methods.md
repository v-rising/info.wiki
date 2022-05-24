Type: GameObjectMaterialChange


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialChangeSystem_Hybrid/GameObjectMaterialChange
	System.Int32 CompareTo(ProjectM.Sequencer.MaterialChangeSystem_Hybrid/GameObjectMaterialChange other)

		System.Int32 instanceID = .GetInstanceID()

		System.Int32 instanceID2 = .GetInstanceID()

		System.Int32 int32 = .CompareTo(instanceID2) //(Int32 value)

		if (int32 == 0)
		    System.Int32 rendererMask = other.RendererMask

		    System.Int32 int322 = .CompareTo(rendererMask) //(Int32 value)
		endif
        
		return int32
		throw new System.NullReferenceException()


