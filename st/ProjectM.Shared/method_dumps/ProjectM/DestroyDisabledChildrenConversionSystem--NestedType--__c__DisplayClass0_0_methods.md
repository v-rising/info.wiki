Type: <>c__DisplayClass0_0


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDisabledChildrenConversionSystem/<>c__DisplayClass0_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDisabledChildrenConversionSystem/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__0(UnityEngine.Transform transform)

		UnityEngine.GameObject gameObject = transform.gameObject

		System.Boolean activeSelf = gameObject.activeSelf

		if (activeSelf == False)

		    UnityEngine.Transform parent = transform.parent
		    ulong local9 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(parent, local9) //(Object x, Object y)

		    if (boolean != False)

		        UnityEngine.GameObject gameObject2 = transform.gameObject

		        System.String name = gameObject2.name

		        System.String string = System.String.Concat("Found disabled root object: ", name) //(String str0, String str1)

		        UnityEngine.GameObject gameObject3 = transform.gameObject

		        UnityEngine.Debug.LogError(string, gameObject3) //(Object message, Object context)
		    endif
            
		    System.Collections.Generic.List`1<UnityEngine.Transform> transformsToDestroy = this.transformsToDestroy

		    transformsToDestroy.Add(transform) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()


