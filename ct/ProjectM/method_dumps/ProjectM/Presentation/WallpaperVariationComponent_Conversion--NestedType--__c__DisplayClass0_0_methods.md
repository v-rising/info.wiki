Type: <>c__DisplayClass0_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperVariationComponent_Conversion/<>c__DisplayClass0_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperVariationComponent_Conversion/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__0(ProjectM.Presentation.WallpaperVariationComponent fadeoutComponent)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<Unity.Entities.Entity> faders = this.faders

		faders.Clear()
		ProjectM.Presentation.WallpaperVariationComponent_Conversion <>4__this = this.<>4__this

		UnityEngine.GameObject gameObject = fadeoutComponent.gameObject
		System.Collections.Generic.List`1<Unity.Entities.Entity> faders2 = this.faders

		<>4__this.FillFadersRecursively(gameObject, faders2) //(GameObject gameObject, List`1 faders)
		ProjectM.Presentation.WallpaperVariationComponent_Conversion <>4__this2 = this.<>4__this

		Unity.Entities.Entity primaryEntity = <>4__this2.GetPrimaryEntity(fadeoutComponent) //(Component component)
		ProjectM.Presentation.WallpaperVariationComponent_Conversion <>4__this3 = this.<>4__this

		Unity.Entities.EntityManager dstEntityManager = <>4__this3.DstEntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Presentation.WallpaperFadeOutBuffer> dynamicBuffer = .AddBuffer<ProjectM.Presentation.WallpaperFadeOutBuffer>()
		System.Collections.Generic.List`1<Unity.Entities.Entity> faders3 = this.faders

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Int32 int32 = .Add(local3) //(T elem)
		endif
        

		.Dispose()

		if (local24 != 0)
            goto INSN_1818780AC
        endif
		return

		INSN_1818780AC:


