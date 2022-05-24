Type: Motion2DComponent`1


	Generated Pseudocode:

	Declaring Type: StunShared.UI.Motion2DComponent`1
	static StunShared.UI.Motion2DComponent`1<T> Create(UnityEngine.GameObject go)
		ulong local1 = 0

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_1837BE3C1
        endif

		INSN_1837BE3C1:
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(local1, local3) //(Object x, Object y)
		go. = local1
		return go
		throw new System.NullReferenceException()


