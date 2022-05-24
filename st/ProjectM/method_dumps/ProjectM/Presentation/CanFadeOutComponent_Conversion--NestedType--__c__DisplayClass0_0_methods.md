Type: <>c__DisplayClass0_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CanFadeOutComponent_Conversion/<>c__DisplayClass0_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.CanFadeOutComponent_Conversion/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__0(ProjectM.Presentation.CanFadeOutComponent fadeoutComponent)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<Unity.Entities.Entity> faders = this.faders

		faders.Clear()
		ProjectM.Presentation.CanFadeOutComponent_Conversion <>4__this = this.<>4__this

		UnityEngine.GameObject gameObject = fadeoutComponent.gameObject
		System.Collections.Generic.List`1<Unity.Entities.Entity> faders2 = this.faders

		ProjectM.Presentation.CanFadeOutComponent_Conversion.FillAndSetupFadersRecursively(<>4__this, gameObject, faders2) //(GameObjectConversionSystem converisonSystem, GameObject gameObject, List`1 faders)
		ProjectM.Presentation.CanFadeOutComponent_Conversion <>4__this2 = this.<>4__this

		Unity.Entities.Entity primaryEntity = <>4__this2.GetPrimaryEntity(fadeoutComponent) //(Component component)
		ProjectM.Presentation.CanFadeOutComponent_Conversion <>4__this3 = this.<>4__this

		Unity.Entities.EntityManager dstEntityManager = <>4__this3.DstEntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Presentation.FadeOutBuffer> dynamicBuffer = .AddBuffer<ProjectM.Presentation.FadeOutBuffer>()
		System.Collections.Generic.List`1<Unity.Entities.Entity> faders3 = this.faders

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Int32 int32 = .Add(local3) //(T elem)
		endif
        

		.Dispose()

		if (local24 != 0)
            goto INSN_18470E92C
        endif
		return

		INSN_18470E92C:


