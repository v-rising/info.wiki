Type: UnitBloodType


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitBloodType
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitBloodType
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local3 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()
		ulong local9 = 0

		System.Boolean boolean2 = .AddComponentData<Unity.Entities.Prefab>(entity, local9) //(Entity entity, T componentData)

		System.String name = base.name

		System.String string = System.String.Concat("(UnitBloodType) ", name) //(String str0, String str1)

		Unity.Entities.DynamicBuffer`1<ProjectM.UI.UnitBloodTypeBuffs> dynamicBuffer = .AddBuffer<ProjectM.UI.UnitBloodTypeBuffs>()
		ulong local16 = 0
		ulong local17 = 0
		System.Collections.Generic.List`1<ProjectM.UI.UnitBloodType/BloodTypeBuff> buffs = this.Buffs
		System.Int32 32 = 32

		while (local17 < )
		    ulong local20 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    System.Int32 count = local20.Count
		    System.Collections.Generic.List`1<ProjectM.UI.UnitBloodType/BloodTypeBuff> buffs2 = this.Buffs
		    ulong local25 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		    System.Int32 int32 = .Add()
		    System.Collections.Generic.List`1<ProjectM.UI.UnitBloodType/BloodTypeBuff> buffs3 = this.Buffs
		    local16 += 1
		     += 16
		    local17 = local16
		endwhile
        
		ProjectM.UI.ManagedUnitBloodTypeData managedUnitBloodTypeData = new ProjectM.UI.ManagedUnitBloodTypeData()

		managedUnitBloodTypeData..ctor()
		StunLocalization.LocalizationKey name2 = this.Name
		managedUnitBloodTypeData.Name = name2
		UnityEngine.Sprite icon = this.Icon
		managedUnitBloodTypeData.Icon = icon
		UnityEngine.Sprite icon2 = this.Icon2
		managedUnitBloodTypeData.Icon2 = icon2

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		GameDataConversionUtilities.RegisterPrefab()

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.UI.ManagedUnitBloodTypeData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitBloodType
	ProjectM.PrefabGUID GetPrefabGUID()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitBloodType
	System.Void .ctor()

		base..ctor()
		return


