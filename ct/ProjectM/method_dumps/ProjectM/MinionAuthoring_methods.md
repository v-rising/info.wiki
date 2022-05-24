Type: MinionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.MinionAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.MinionMasterDeathAction masterDeathAction = this.MasterDeathAction
		ulong local5 = 0

		if (masterDeathAction == 3)
		    ProjectM.PrefabGuidComponent buff = this.Buff

		    System.Int32 guidHash = buff.GuidHash
		endif
        
		ulong local10 = 0
		ulong local11 = 0
		System.Boolean includeInMinionCount = this.IncludeInMinionCount

		System.Boolean boolean = .AddComponentData<ProjectM.Minion>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionAuthoring
	System.Void .ctor()
		this.IncludeInMinionCount = True

		base..ctor()
		return


