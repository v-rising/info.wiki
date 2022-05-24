Type: ServantDataAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantDataAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.ServantTypeData>()
		ProjectM.BasicTimerSettings convertingDuration = this.ConvertingDuration
		ulong local10 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(convertingDuration, local10) //(Object x, Object y)

		if (boolean2 != False)
		    ProjectM.BasicTimerSettings convertingDuration2 = this.ConvertingDuration
		else
		endif
        
		ProjectM.BasicTimerSettings revivingDuration = this.RevivingDuration
		ulong local15 = 0
		ulong local16 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(revivingDuration, local16) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1847FF870
        endif
		ProjectM.BasicTimerSettings revivingDuration2 = this.RevivingDuration

		INSN_1847FF870:
		local19 = local20

		System.Boolean boolean4 = revivingDuration.AddComponentData<ProjectM.ServantData>(entity, local15) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantConvertRequirement> dynamicBuffer = revivingDuration.AddBuffer<ProjectM.ServantConvertRequirement>(entity) //(Entity entity)
		ProjectM.SharedItemRequirementAsset convertCost = this.ConvertCost
		ulong local26 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(convertCost, local26) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_1847FF996
        endif
		ProjectM.SharedItemRequirementAsset convertCost2 = this.ConvertCost
		System.Collections.Generic.List`1<ProjectM.ItemCost> requirements = convertCost2.Requirements

		System.Boolean isNullOrEmpty = ProjectM.EnumerableExtensions.IsNullOrEmpty<ProjectM.ItemCost>(requirements) //(IEnumerable`1 source)

		if (isNullOrEmpty != False)
            goto INSN_1847FF996
        endif
		ProjectM.SharedItemRequirementAsset convertCost3 = this.ConvertCost
		System.Collections.Generic.List`1<ProjectM.ItemCost> requirements2 = convertCost3.Requirements

		if ( > 0)
            goto INSN_1847FF95D
        endif
		ulong local33 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_1847FF95D:
		T[] _items = requirements2._items
		T local35 = _items[0]
		T local36 = _items[0]
		ulong local37 = 0

		[instruction error - managed method being called is null]

		System.Int32 int32 = local36.Add(local37) //(T elem)

		INSN_1847FF996:

		System.Boolean boolean6 = local36.AddComponent<ProjectM.NPCServantColorIndex>(entity) //(Entity entity)

		System.Boolean boolean7 = local36.AddComponent<ProjectM.ServantConnectedCoffin>(entity) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.PerksBuffer> dynamicBuffer2 = local36.AddBuffer<ProjectM.PerksBuffer>(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantDataAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.ServantConnectedCoffin>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.NPCServantColorIndex>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.PerksBuffer>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantDataAuthoring
	System.Void .ctor()
		this.ReviveCostModifier = 0.5

		base..ctor()
		return


