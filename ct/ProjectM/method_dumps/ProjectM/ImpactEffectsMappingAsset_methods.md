Type: ImpactEffectsMappingAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.ImpactEffectsMappingAsset
	ProjectM.PrefabGUID get_PrefabGUID()
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.ImpactEffectsMappingAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local3 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local9 = prefabGUID.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()
		ulong local11 = 0

		System.Boolean boolean2 = .AddComponentData<Unity.Entities.Prefab>(entity, local11) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.ImpactMaterialMappingBuffer> dynamicBuffer = .AddBuffer<ProjectM.Sequencer.ImpactMaterialMappingBuffer>()
		ProjectM.ImpactEffectsMappingAsset/ImpactMaterialDataArray impactMaterials = this.ImpactMaterials
		ulong local15 = 0
		ulong local16 = 0

		System.Int32 count = impactMaterials.Count

		if (local16 < count)
		    ProjectM.ImpactEffectsMappingAsset/ImpactMaterialDataArray impactMaterials2 = this.ImpactMaterials

		    T item = .Item
		    ProjectM.ImpactEffectsMappingAsset/ImpactMaterialDataArray impactMaterials3 = this.ImpactMaterials

		    T item2 = .Item

		    ProjectM.SequenceGUID sequenceGUID = .Convert(this, conversionSystem) //(Object creator, GameObjectConversionSystem conversionSystem)

		    Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.ImpactMaterialMappingBuffer> buffer = .GetBuffer<ProjectM.Sequencer.ImpactMaterialMappingBuffer>()

		    System.Int32 int32 = .Add()
		    ProjectM.ImpactEffectsMappingAsset/ImpactMaterialDataArray impactMaterials4 = this.ImpactMaterials
		    local15 += 1
		endif
        

		System.String name = base.name

		System.String string = System.String.Concat("(ImpactEffectsMappingAsset) ", name) //(String str0, String str1)
		System.String _Guid2 = this._Guid

		ProjectM.PrefabGUID prefabGUID2 = ProjectM.PrefabGUID.FromGuidString(_Guid2) //(String assetGuid)
		System.Int32 local37 = prefabGUID2.GuidHash

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		GameDataConversionUtilities.RegisterPrefab()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ImpactEffectsMappingAsset
	System.Void .ctor()

		base..ctor()
		return


