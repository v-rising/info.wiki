Type: GridHash


	Generated Pseudocode:

	Declaring Type: MagicaCloth.GridHash
	System.Void Create(System.Single gridSize)
		System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>> dictionary = new System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>>()

		dictionary..ctor()
		this.gridMap = dictionary
		this.gridSize = gridSize
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GridHash
	System.Void AddPoint(Unity.Mathematics.float3 pos, System.Int32 id)
		MagicaCloth.GridHash/Point point = new MagicaCloth.GridHash/Point()

		point..ctor()
		System.Single single = pos.z
		point.pos.z = single
		point.id = id

		System.UInt32 gridHash = MagicaCloth.GridHash.GetGridHash()
		System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>> gridMap = this.gridMap
		throw new System.NullReferenceException()

		if (local10 == 0)
		    System.Collections.Generic.List`1<MagicaCloth.GridHash/Point> list = new System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>()

		    list..ctor()

		    list.Add(point) //(T item)
		    System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>> gridMap2 = this.gridMap
		    throw new System.NullReferenceException()
		    return
		endif
        
		System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>> gridMap3 = this.gridMap

		System.Collections.Generic.List`1<MagicaCloth.GridHash/Point> item = gridMap3.Item

		item.Add(point) //(T item)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GridHash
	System.Void Remove(Unity.Mathematics.float3 pos, System.Int32 id)
		System.Single single = pos.z

		System.UInt32 gridHash = MagicaCloth.GridHash.GetGridHash()
		System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>> gridMap = this.gridMap
		throw new System.NullReferenceException()

		if (local8 == 0)

		    UnityEngine.Debug.LogError("remove faild!") //(Object message)
		    return
		endif
        
		System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>> gridMap2 = this.gridMap

		System.Collections.Generic.List`1<MagicaCloth.GridHash/Point> item = gridMap2.Item
		ulong local12 = 0
		System.Int32 32 = 32
		System.Int32 _size = item._size

		if (local12 < _size)
		    ulong local14 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = item._items
		     local16 = _items[]

		    if ("{il2cpp array field local16->}" == id)
                goto INSN_181FA8F1E
            endif
		    local12 += 1
		     += 8

		    INSN_181FA8F1E:

		    item.RemoveAt(local12) //(Int32 index)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GridHash
	System.Void Clear()
		System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>> gridMap = this.gridMap

		gridMap.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GridHash
	static Unity.Mathematics.int3 GetGridPos(Unity.Mathematics.float3 pos, System.Single gridSize)
		pos.z = Math
		return pos



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GridHash
	static System.UInt32 GetGridHash(Unity.Mathematics.int3 pos)
		return constant1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GridHash
	static System.UInt32 GetGridHash(Unity.Mathematics.float3 pos, System.Single gridSize)
		System.Single single = pos.z
		return Math



	Generated Pseudocode:

	Declaring Type: MagicaCloth.GridHash
	System.Void .ctor()
		this.gridSize = 0.1

		base..ctor()
		return


