Type: JumpFromCliffsComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent jumpDownTravelSpell = this.JumpDownTravelSpell
		ulong local5 = 0

		System.Int32 guidHash = jumpDownTravelSpell.GuidHash
		ProjectM.PrefabGuidComponent jumpUpBuff = this.JumpUpBuff
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(jumpUpBuff, local10) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent jumpUpBuff2 = this.JumpUpBuff

		    System.Int32 guidHash2 = jumpUpBuff2.GuidHash
		else
		endif
        

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()
		System.UInt16 _Identifier = modifiableFloat._Identifier
		ulong local23 = 0
		ProjectM.Tiles.MapCollisionFlags checkAgainstMapFlags = this.CheckAgainstMapFlags

		ProjectM.ModifiableBool modifiableBool2 = ProjectM.ModifiableBool.Create()

		System.Boolean boolean2 = .AddComponentData<ProjectM.JumpFromCliffs>(entity, local23) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.JumpFromCliffsComponent
	System.Void .ctor()
		this.CheckAgainstMapFlags = 16

		base..ctor()
		return


