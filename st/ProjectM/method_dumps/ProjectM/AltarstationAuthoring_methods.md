Type: AltarstationAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.AltarstationAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		Unity.Entities.DynamicBuffer`1<ProjectM.AltarRequirementBuffer> dynamicBuffer = .AddBuffer<ProjectM.AltarRequirementBuffer>()
		ulong local7 = 0
		ProjectM.AltarstationAuthoring/AltarRequirement[] requirements = this.Requirements

		while (local7 < requirements.Length)
		    System.Int32 2 = 2
		     += 2

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean != False)
		        ProjectM.AltarstationAuthoring/AltarRequirement[] requirements2 = this.Requirements

		        ProjectM.PrefabGuidComponent component2 = .GetComponent<ProjectM.PrefabGuidComponent>()
		        ProjectM.AltarstationAuthoring/AltarRequirement[] requirements3 = this.Requirements
		        local7 += local7
		        ulong local15 = 0

		        System.Int32 guidHash = component2.GuidHash

		        System.Int32 int32 = component2.Add(local15) //(T elem)
		    endif
            
		    ProjectM.AltarstationAuthoring/AltarRequirement[] requirements4 = this.Requirements
		    local7 += 1
		endwhile
        

		Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.InventoryBuffer>(local7) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> dynamicBuffer3 = .AddBuffer<ProjectM.Restricted_InventoryBuffer>(local7) //(Entity entity)
		ProjectM.AltarstationAuthoring/AltarRequirement[] requirements5 = this.Requirements
		System.Int32 length = requirements5.Length

		if (local7 >= length)
            goto INSN_18492DD18
        endif
		local7 += 2
		local7 += local7

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		if (boolean2 == False)
            goto INSN_18492DD0F
        endif

		ProjectM.PrefabGuidComponent component3 = local23.GetComponent<ProjectM.PrefabGuidComponent>()

		Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> buffer = local23.GetBuffer<ProjectM.InventoryBuffer>()
		ulong local29 = 0

		System.Int32 int322 = .Add()

		Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer2 = .GetBuffer<ProjectM.Restricted_InventoryBuffer>()
		ulong local33 = 0

		System.Int32 guidHash2 = component3.GuidHash

		System.Int32 int323 = component3.Add()

		INSN_18492DD0F:
		local7 += 1

		INSN_18492DD18:
		ProjectM.AltarstationAuthoring/AltarRequirement[] requirements6 = this.Requirements
		System.Int32 length2 = requirements6.Length

		System.Boolean boolean3 = local7.AddComponentData<ProjectM.InventoryOwner>()
		ulong local41 = 0

		[instruction error - managed method being called is null]
		ProjectM.PrefabGuidComponent abilityGuidPrefab = this.AbilityGuidPrefab
		ulong local44 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(abilityGuidPrefab, local44) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_18492DDAE
        endif
		ProjectM.PrefabGuidComponent abilityGuidPrefab2 = this.AbilityGuidPrefab

		System.Int32 guidHash3 = abilityGuidPrefab2.GuidHash

		INSN_18492DDAE:

		System.Boolean boolean5 = abilityGuidPrefab2.AddComponentData<ProjectM.Altarstation>()

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> dynamicBuffer4 = .AddBuffer<ProjectM.StationBonusBuffer>(entity) //(Entity entity)
		ProjectM.AltarstationAuthoring/StationBonusArray bonuses = this.Bonuses

		System.Int32 length3 = bonuses.Length

		if (local7 >= length3)
            goto INSN_18492DEBA
        endif
		ProjectM.AltarstationAuthoring/StationBonusArray bonuses2 = this.Bonuses

		ProjectM.StationBonusDataComponent item = bonuses2.Item
		ulong local56 = 0

		System.Boolean boolean6 = UnityEngine.Object.op_Equality(item, local56) //(Object x, Object y)

		if (boolean6 != False)
            goto INSN_18492DEA2
        endif

		ProjectM.PrefabGuidComponent component4 = item.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash4 = component4.GuidHash

		System.Int32 int324 = component4.Add(guidHash4) //(T elem)

		INSN_18492DEA2:
		ProjectM.AltarstationAuthoring/StationBonusArray bonuses3 = this.Bonuses
		local7 += 1

		if (bonuses3 != 0)
            goto INSN_18492DE00
        endif

		INSN_18492DEBA:
		ProjectM.ManagedAltarstationData managedAltarstationData = new ProjectM.ManagedAltarstationData()

		managedAltarstationData..ctor()
		StunLocalization.LocalizationKey description = this.Description
		managedAltarstationData.Description = description
		UnityEngine.Sprite backgroundImage = this.BackgroundImage
		managedAltarstationData.BackgroundImage = backgroundImage

		System.Int32 guidHash5 = component3.GuidHash

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedAltarstationData>()

		System.Int32 guidHash6 = component3.GuidHash

		GameDataConversionUtilities.RegisterDataEvent<ProjectM.Altarstation>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AltarstationAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.InventoryBuffer>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AltarstationAuthoring
	System.Void .ctor()

		base..ctor()
		return


