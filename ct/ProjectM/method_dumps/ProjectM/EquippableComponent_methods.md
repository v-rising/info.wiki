Type: EquippableComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.EquippableComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent buffComponent = this.BuffComponent
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(buffComponent, local6) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.PrefabGuidComponent buffComponent2 = this.BuffComponent

		    System.Int32 guidHash = buffComponent2.GuidHash
		else
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		endif
        
		ProjectM.EquipmentSetAsset equipmentSet = this.EquipmentSet
		ulong local15 = 0
		ulong local16 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(equipmentSet, local16) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182258B2F
        endif
		ProjectM.EquipmentSetAsset equipmentSet2 = this.EquipmentSet

		ProjectM.PrefabGUID prefabGuid = equipmentSet2.PrefabGuid

		INSN_182258B2F:
		ulong local21 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean3 = local21.AddComponentData<ProjectM.EquippableData>(entity, local15) //(Entity entity, T componentData)

		if (this.EquipmentType != 0)
            goto INSN_182258BA1
        endif
		System.Boolean hideCharacterHeadOnEquip = this.HideCharacterHeadOnEquip

		System.Boolean boolean4 = hideCharacterHeadOnEquip.AddComponentData<ProjectM.HeadgearToggleData>(entity, local15) //(Entity entity, T componentData)

		INSN_182258BA1:
		ulong local28 = 0

		[instruction error - managed method being called is null]
		ulong local29 = 0

		[instruction error - managed method being called is null]
		ulong local30 = 0
		  = boolean4.

		[instruction error - managed method being called is null]

		System.Boolean boolean5 = local30.AddComponentData<ProjectM.Equippable>(entity, local29) //(Entity entity, T componentData)
		ProjectM.Hybrid.HybridEquipmentComponent model = this.Model
		ulong local34 = 0

		System.Boolean boolean6 = UnityEngine.Object.op_Inequality(model, local34) //(Object x, Object y)

		if (boolean6 != False)
            goto INSN_182258C8A
        endif
		ProjectM.Hybrid.HybridEquipmentComponent femaleModel = this.FemaleModel
		ulong local38 = 0

		System.Boolean boolean7 = UnityEngine.Object.op_Inequality(femaleModel, local38) //(Object x, Object y)

		if (boolean7 == False)
            goto INSN_182258D7A
        endif

		INSN_182258C8A:
		ProjectM.Hybrid.HybridEquipmentComponent model2 = this.Model
		ulong local42 = 0

		System.Boolean boolean8 = UnityEngine.Object.op_Inequality(model2, local42) //(Object x, Object y)

		if (boolean8 == False)
            goto INSN_182258CC7
        endif

		INSN_182258CC7:
		ProjectM.Hybrid.HybridEquipmentComponent femaleModel2 = this.FemaleModel
		ulong local48 = 0

		System.Boolean boolean9 = UnityEngine.Object.op_Inequality(femaleModel2, local48) //(Object x, Object y)

		if (boolean9 == False)
            goto INSN_182258D03
        endif

		INSN_182258D03:
		ProjectM.Hybrid.HybridEquipmentComponent model3 = this.Model
		ProjectM.HybridEquipment hybridEquipment = new ProjectM.HybridEquipment()

		hybridEquipment..ctor()

		UnityEngine.GameObject gameObject = femaleModel2.gameObject
		hybridEquipment.MalePrefab = gameObject

		UnityEngine.GameObject gameObject2 = model3.gameObject
		hybridEquipment.FemalePrefab = gameObject2

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.HybridEquipment>()

		INSN_182258D7A:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquippableComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Equippable>(this) //(StunlockBehaviour componentSource)

		base.GetRequiredNetworked(syncedCollection) //(SyncedCollection syncedCollection)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquippableComponent
	System.Void .ctor()

		base..ctor()
		return


