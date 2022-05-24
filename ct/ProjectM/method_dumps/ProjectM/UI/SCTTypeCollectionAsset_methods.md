Type: SCTTypeCollectionAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SCTTypeCollectionAsset
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SCTTypeCollectionAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()
		ProjectM.UI.SCT_Type damageDone_Type = this.DamageDone_Type
		System.String _Guid2 = damageDone_Type._Guid

		System.Int32 hashCode2 = _Guid2.GetHashCode()
		ProjectM.UI.SCT_Type damageTaken_Type = this.DamageTaken_Type
		System.String _Guid3 = damageTaken_Type._Guid

		System.Int32 hashCode3 = _Guid3.GetHashCode()
		ProjectM.UI.SCT_Type resourceGain_Type = this.ResourceGain_Type
		System.String _Guid4 = resourceGain_Type._Guid

		System.Int32 hashCode4 = _Guid4.GetHashCode()
		ProjectM.UI.SCT_Type needBetterTool_Type = this.NeedBetterTool_Type
		System.String _Guid5 = needBetterTool_Type._Guid

		System.Int32 hashCode5 = _Guid5.GetHashCode()
		ProjectM.UI.SCT_Type needExplosives_Type = this.NeedExplosives_Type
		System.String _Guid6 = needExplosives_Type._Guid

		System.Int32 hashCode6 = _Guid6.GetHashCode()
		ProjectM.UI.SCT_Type missingMaterials_Type = this.MissingMaterials_Type
		System.String _Guid7 = missingMaterials_Type._Guid

		System.Int32 hashCode7 = _Guid7.GetHashCode()
		ProjectM.UI.SCT_Type requiresRecipe_Type = this.RequiresRecipe_Type
		System.String _Guid8 = requiresRecipe_Type._Guid

		System.Int32 hashCode8 = _Guid8.GetHashCode()
		ProjectM.UI.SCT_Type critDamage_Type = this.CritDamage_Type
		System.String _Guid9 = critDamage_Type._Guid

		System.Int32 hashCode9 = _Guid9.GetHashCode()
		ProjectM.UI.SCT_Type healing_Type = this.Healing_Type
		System.String _Guid10 = healing_Type._Guid

		System.Int32 hashCode10 = _Guid10.GetHashCode()
		ProjectM.UI.SCT_Type absorb_Type = this.Absorb_Type
		System.String _Guid11 = absorb_Type._Guid

		System.Int32 hashCode11 = _Guid11.GetHashCode()
		ProjectM.UI.SCT_Type inventoryFull_Type = this.InventoryFull_Type
		System.String _Guid12 = inventoryFull_Type._Guid

		System.Int32 hashCode12 = _Guid12.GetHashCode()
		ProjectM.UI.SCT_Type haveEquippedItems_Type = this.HaveEquippedItems_Type
		System.String _Guid13 = haveEquippedItems_Type._Guid

		System.Int32 hashCode13 = _Guid13.GetHashCode()
		ProjectM.UI.SCT_Type igniteExtinguished_Type = this.IgniteExtinguished_Type
		System.String _Guid14 = igniteExtinguished_Type._Guid

		System.Int32 hashCode14 = _Guid14.GetHashCode()
		ProjectM.UI.SCT_Type generic_Type = this.Generic_Type
		System.String _Guid15 = generic_Type._Guid

		System.Int32 hashCode15 = _Guid15.GetHashCode()
		ProjectM.UI.SCT_Type bloodEssence_Type = this.BloodEssence_Type
		System.String _Guid16 = bloodEssence_Type._Guid

		System.Int32 hashCode16 = _Guid16.GetHashCode()
		ProjectM.UI.SCT_Type localChat_Type = this.LocalChat_Type
		System.String _Guid17 = localChat_Type._Guid

		System.Int32 hashCode17 = _Guid17.GetHashCode()
		ProjectM.UI.SCT_Type castFailResult_Type = this.CastFailResult_Type
		System.String _Guid18 = castFailResult_Type._Guid

		System.Int32 hashCode18 = _Guid18.GetHashCode()
		ProjectM.UI.SCT_Type mAXHeal_Type = this.MAXHeal_Type
		System.String _Guid19 = mAXHeal_Type._Guid

		System.Int32 hashCode19 = _Guid19.GetHashCode()
		ProjectM.UI.SCT_Type cannotTeleport_Type = this.CannotTeleport_Type
		System.String _Guid20 = cannotTeleport_Type._Guid

		System.Int32 hashCode20 = _Guid20.GetHashCode()
		ProjectM.UI.SCT_Type pvPProtectedIN_Type = this.PvPProtectedIN_Type
		System.String _Guid21 = pvPProtectedIN_Type._Guid

		System.Int32 hashCode21 = _Guid21.GetHashCode()
		ProjectM.UI.SCT_Type pvPProtectedOUT_Type = this.PvPProtectedOUT_Type
		System.String _Guid22 = pvPProtectedOUT_Type._Guid

		System.Int32 hashCode22 = _Guid22.GetHashCode()
		ProjectM.UI.SCT_Type woodenWall_Type = this.WoodenWall_Type
		System.String _Guid23 = woodenWall_Type._Guid

		System.Int32 hashCode23 = _Guid23.GetHashCode()
		ProjectM.UI.SCT_Type stoneWall_Type = this.StoneWall_Type
		System.String _Guid24 = stoneWall_Type._Guid

		System.Int32 hashCode24 = _Guid24.GetHashCode()

		System.Boolean boolean = _Guid24.AddComponentData<ProjectM.PrefabGUID>()
		ulong local78 = 0

		System.Boolean boolean2 = _Guid24.AddComponentData<Unity.Entities.Prefab>(entity, local78) //(Entity entity, T componentData)

		System.Boolean boolean3 = _Guid24.AddComponentData<ProjectM.SCTTypeCollection>(entity, local78) //(Entity entity, T componentData)

		System.String name = base.name

		System.String string = System.String.Concat("(SCTTypeCollection) ", name) //(String str0, String str1)

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString("(SCTTypeCollection) ") //(String hexString)

		GameDataConversionUtilities.RegisterPrefab()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SCTTypeCollectionAsset
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SCTTypeCollectionAsset
	System.Void .ctor()

		base..ctor()
		return


