Type: GroupHeightsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileHeightsConversionSystem/GroupHeightsJob
	System.Void Execute(System.Int32 index)
		ulong local2 = 0

		T item = .Item

		System.Boolean boolean = .TryGetFirstValue()

		if (boolean != False)

		    System.Boolean isCreated = .IsCreated

		    if (isCreated == False)

		        System.Int32 int32 = .Count()
		        ulong local10 = 0
		        System.Int32 2 = 2

		        ..ctor(int32, 2) //(Int32 capacity, Allocator allocator)
		        this.TempHeightHashMap = local10
		    endif
            

		    .Clear()

		    System.Boolean boolean2 = .Add()
		    ulong local12 = 0

		    Unity.Mathematics.float2 pivotOffset = ProjectM.Tiles.TilePivot.GetPivotOffset()
		    ulong local15 = 0

		    System.Int32 int322 = UnityEngine.Mathf.FloorToInt(local2) //(Single f)
		    index = int322

		    System.Int32 int323 = UnityEngine.Mathf.FloorToInt()
		    int323 = index

		    if (local21 != 0)
                goto INSN_181D01C80
            endif

		    if (local21 != 0)
                goto INSN_181D01C80
            endif

		    System.Boolean boolean3 = .TryGetValue(index, local12) //(TKey key, TValue& item)

		    if (boolean3 != False)
                goto INSN_181D01C46
            endif

		    INSN_181D01C46:

		    [instruction error - managed method being called is null]

		    if (boolean3 != False)
                goto INSN_181D01C67
            endif

		    INSN_181D01C67:

		    .set_Item(index, local12) //(TKey key, TValue value)

		    INSN_181D01C80:

		    System.Boolean boolean4 = .TryGetNextValue(local2, local12) //(TValue& item, NativeMultiHashMapIterator`1& it)

		    if (boolean4 != False)
                goto INSN_181D01B20
            endif

		    Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays()

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_181D01D95
            endif

		    .Add()
		    local15 += 1
		    System.Int32 8 = 8
		    System.Int32 4 = 4

		    System.Int32 length2 = .Length

		    INSN_181D01D95:
		endif
        
		return


