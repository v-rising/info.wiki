Type: <>c__DisplayClass0_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabComponent_Conversion/<>c__DisplayClass0_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabComponent_Conversion/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.Presentation.ProxyPrefabComponent proxyPrefabComponent)

		UnityEngine.Transform transform = proxyPrefabComponent.transform
		ulong local5 = 0

		System.Int32 childCount = transform.childCount

		if (local5 < childCount)
		    ProjectM.Presentation.ProxyPrefabComponent_Conversion <>4__this = this.<>4__this
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup = this.gameObjectLookup

		    UnityEngine.Transform child = transform.GetChild(local5) //(Int32 index)

		    ProjectM.ConversionUtilities.DestroyEntityAndChildren(<>4__this, gameObjectLookup, child) //(GameObjectConversionSystem conversionSystem, GameObjectLookupConversionSystem gameObjectLookup, Transform transform)
		    local5 += 1
		endif
        
		return
		throw new System.NullReferenceException()


