Type: UseHybridModel


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModel
	System.Object System.ICloneable.Clone()
		ProjectM.Hybrid.UseHybridModel useHybridModel = new ProjectM.Hybrid.UseHybridModel()

		useHybridModel..ctor()
		UnityEngine.GameObject[] prefabs = this.Prefabs

		UnityEngine.GameObject[] gameObjectArray = System.Linq.Enumerable.ToArray<UnityEngine.GameObject>(prefabs) //(IEnumerable`1 source)
		useHybridModel.Prefabs = gameObjectArray
		UnityEngine.GameObject override = this.Override
		useHybridModel.Override = override
		ProjectM.NPCServantSkinColorCollection skinColorCollection = this.SkinColorCollection
		useHybridModel.SkinColorCollection = skinColorCollection
		System.Boolean useSkinColorCollection = this.UseSkinColorCollection
		useHybridModel.UseSkinColorCollection = useSkinColorCollection
		return useHybridModel
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModel
	System.Void .ctor()

		base..ctor()
		return


