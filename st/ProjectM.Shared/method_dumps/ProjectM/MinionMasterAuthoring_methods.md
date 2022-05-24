Type: MinionMasterAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.MinionMasterAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Int32 maxMinions = this.MaxMinions
		ulong local5 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.MinionMaster>()

		Unity.Entities.DynamicBuffer`1<ProjectM.MaxMinionsPerPlayerElement> dynamicBuffer = .AddBuffer<ProjectM.MaxMinionsPerPlayerElement>()
		System.Int32[] maxMinionsPerPlayer = this.MaxMinionsPerPlayer
		System.Int32 length = maxMinionsPerPlayer.Length

		if (local5 < length)
		    System.Int32 int32 = maxMinionsPerPlayer[local5]

		    System.Int32 int322 = .Add(int32) //(T elem)
		    local5 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionMasterAuthoring
	System.Void .ctor()
		this.MaxMinions = 10

		base..ctor()
		return


