Type: BuffResistancesAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffResistancesAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.BuffResistanceAsset resistanceSetting = this.ResistanceSetting
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(resistanceSetting, local6) //(Object x, Object y)

		if (boolean != False)
		    ulong local8 = 0

		    [instruction error - managed method being called is null]
		else
		    ProjectM.BuffResistanceAsset resistanceSetting2 = this.ResistanceSetting
		    System.String _Guid = resistanceSetting2._Guid

		    ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		endif
        
		ulong local13 = 0

		[instruction error - managed method being called is null]

		ProjectM.ModifiableEntity modifiableEntity = ProjectM.ModifiableEntity.Create()
		System.UInt16 _Identifier = modifiableEntity._Identifier

		System.Boolean boolean2 = .AddComponentData<ProjectM.BuffResistances>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffResistancesAuthoring
	System.Void .ctor()

		base..ctor()
		return


