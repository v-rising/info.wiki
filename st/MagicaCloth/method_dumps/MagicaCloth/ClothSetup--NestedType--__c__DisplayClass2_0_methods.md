Type: <>c__DisplayClass2_0


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup/<>c__DisplayClass2_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup/<>c__DisplayClass2_0
	System.UInt32 <ClothInit>b__0(System.Int32 i)
		MagicaCloth.ClothData clothData = this.clothData

		System.Boolean isFixedVertex = clothData.IsFixedVertex(i) //(Int32 vindex)

		if (isFixedVertex != False)
		else
		    MagicaCloth.ClothData clothData2 = this.clothData

		    System.Boolean isExtendVertex = clothData2.IsExtendVertex(i) //(Int32 vindex)
		endif
        
		System.Func`2<System.Int32,System.UInt32> funcUserFlag = this.funcUserFlag

		if (funcUserFlag == 0)
            goto INSN_18208A716
        endif

		System.UInt32 uInt32 = funcUserFlag.Invoke(i) //(T arg)

		INSN_18208A716:
		MagicaCloth.ClothData clothData3 = this.clothData

		System.Boolean isFlag = clothData3.IsFlag(i, 0x20000) //(Int32 vindex, UInt32 flag)

		if (isFlag == False)
            goto INSN_18208A744
        endif

		INSN_18208A744:
		return uInt32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup/<>c__DisplayClass2_0
	System.Single <ClothInit>b__1(System.Int32 i)
		MagicaCloth.ClothData clothData = this.clothData
		System.Collections.Generic.List`1<System.Single> vertexDepthList = clothData.vertexDepthList
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = vertexDepthList._items
		T t = _items[i]
		return t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ClothSetup/<>c__DisplayClass2_0
	Unity.Mathematics.float3 <ClothInit>b__2(System.Int32 i)
		  = i.
		ulong local2 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = i.

		System.Single radius = local2.GetRadius(i) //(Single depth)
		this. = radius
		return this
		throw new System.NullReferenceException()


