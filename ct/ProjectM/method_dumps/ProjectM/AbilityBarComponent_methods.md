Type: AbilityBarComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBarComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 100 = 100

		ProjectM.ModifiableInt modifiableInt = ProjectM.ModifiableInt.Create()

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.Create()
		System.UInt16 _Identifier = modifiableFloat4._Identifier
		  = _Identifier.
		  = _Identifier.
		  = _Identifier.
		  = _Identifier.
		  = _Identifier.
		  = _Identifier.
		  = _Identifier.
		  = _Identifier.
		  = _Identifier.
		  = _Identifier.

		System.Boolean boolean = .AddComponentData<ProjectM.AbilityBar_Shared>()
		ulong local25 = 0

		System.Boolean boolean2 = .AddComponentData<ProjectM.AbilityBarInitializationState>(entity, local25) //(Entity entity, T componentData)
		ulong local27 = 0

		System.Boolean boolean3 = .AddComponentData<ProjectM.AbilityBar_Server>(entity, local25) //(Entity entity, T componentData)
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.

		System.Boolean boolean4 = .AddComponentData<ProjectM.AbilityBar_Client>()

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> dynamicBuffer = .AddBuffer<ProjectM.AbilityGroupSlotBuffer>(entity) //(Entity entity)
		ProjectM.AbilityBarComponent/AbilityGroupArray abilityGroups = this.AbilityGroups

		System.Int32 length = abilityGroups.Length

		if (local5 < length)
		    ProjectM.AbilityBarComponent/AbilityGroupArray abilityGroups2 = this.AbilityGroups

		    ProjectM.AbilityGroupComponent item = abilityGroups2.Item
		    ulong local36 = 0

		    [instruction error - managed method being called is null]
		    ulong local38 = 0

		    System.Boolean boolean5 = UnityEngine.Object.op_Inequality(item, local38) //(Object x, Object y)

		    if (boolean5 != False)

		        ProjectM.PrefabGuidComponent component = item.GetComponent<ProjectM.PrefabGuidComponent>()

		        System.Int32 guidHash = component.GuidHash
		    endif
            

		    Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer = item.GetBuffer<ProjectM.AbilityGroupSlotBuffer>(local38) //(Entity entity)
		    ulong local44 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Int32 m_InternalCapacity = buffer.m_InternalCapacity

		    System.Int32 int32 = .Add()
		    ProjectM.AbilityBarComponent/AbilityGroupArray abilityGroups3 = this.AbilityGroups
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBarComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.AbilityGroupSlotBuffer>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.AbilityBar_Shared>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityBarComponent
	System.Void .ctor()
		ProjectM.AbilityBarComponent/AbilityGroupArray abilityGroupArray = new ProjectM.AbilityBarComponent/AbilityGroupArray()

		abilityGroupArray..ctor()
		this.AbilityGroups = abilityGroupArray

		base..ctor()
		return


