Type: HybridDefaultEquipmentComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridDefaultEquipmentComponent
	System.Void AddComponent(Unity.Entities.World world, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.Entity hybridEntity)

		Unity.Entities.EntityManager entityManager = world.EntityManager
		ProjectM.PrefabGuidComponent _BootsEquipmentGUID = this._BootsEquipmentGUID
		System.String _Guid = _BootsEquipmentGUID._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		ProjectM.PrefabGuidComponent _ChestEquipmentGUID = this._ChestEquipmentGUID
		System.String _Guid2 = _ChestEquipmentGUID._Guid

		ProjectM.PrefabGUID prefabGUID2 = ProjectM.PrefabGUID.FromGuidString(_Guid2) //(String assetGuid)
		ProjectM.PrefabGuidComponent _GlovesEquipmentGUID = this._GlovesEquipmentGUID
		System.String _Guid3 = _GlovesEquipmentGUID._Guid

		ProjectM.PrefabGUID prefabGUID3 = ProjectM.PrefabGUID.FromGuidString(_Guid3) //(String assetGuid)
		ProjectM.PrefabGuidComponent _LegsEquipmentGUID = this._LegsEquipmentGUID
		System.String _Guid4 = _LegsEquipmentGUID._Guid

		ProjectM.PrefabGUID prefabGUID4 = ProjectM.PrefabGUID.FromGuidString(_Guid4) //(String assetGuid)

		System.Boolean boolean = .AddComponentData<ProjectM.Hybrid.HybridDefaultEquipment>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridDefaultEquipmentComponent
	System.Void .ctor()

		base..ctor()
		return


