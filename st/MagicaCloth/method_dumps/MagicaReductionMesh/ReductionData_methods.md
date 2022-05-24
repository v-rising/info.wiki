Type: ReductionData


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionData
	System.Void ReductionZeroDistance(System.Single radius)
		MagicaReductionMesh.NearPointReduction nearPointReduction = new MagicaReductionMesh.NearPointReduction()

		nearPointReduction..ctor(radius) //(Single radius)
		MagicaReductionMesh.ReductionMesh parent = this.parent
		MagicaReductionMesh.MeshData meshData = parent.meshData

		meshData.SetParent(parent) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData2 = parent.meshData

		nearPointReduction.Create(meshData2) //(MeshData meshData)

		nearPointReduction.Reduction()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionData
	System.Void ReductionRadius(System.Single radius)
		MagicaReductionMesh.NearPointReduction nearPointReduction = new MagicaReductionMesh.NearPointReduction()

		nearPointReduction..ctor(radius) //(Single radius)
		MagicaReductionMesh.ReductionMesh parent = this.parent
		MagicaReductionMesh.MeshData meshData = parent.meshData

		meshData.SetParent(parent) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData2 = parent.meshData

		nearPointReduction.Create(meshData2) //(MeshData meshData)

		nearPointReduction.Reduction()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionData
	System.Void ReductionPolygonLink(System.Single length)
		MagicaReductionMesh.PolygonLinkReduction polygonLinkReduction = new MagicaReductionMesh.PolygonLinkReduction()
		System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point> list = new System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point>()

		list..ctor()
		polygonLinkReduction.pointList = list
		System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point> dictionary = new System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point>()

		dictionary..ctor()
		polygonLinkReduction.pointDict = dictionary

		polygonLinkReduction..ctor()
		polygonLinkReduction.reductionLength = length
		MagicaReductionMesh.ReductionMesh parent = this.parent
		MagicaReductionMesh.MeshData meshData = parent.meshData

		meshData.SetParent(parent) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData2 = parent.meshData

		polygonLinkReduction.Create(meshData2) //(MeshData meshData)

		polygonLinkReduction.Reduction()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionData
	System.Void ReductionBone()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.HashSet`1<UnityEngine.Transform> hashSet = new System.Collections.Generic.HashSet`1<UnityEngine.Transform>()

		hashSet..ctor()
		MagicaReductionMesh.ReductionMesh parent = this.parent
		MagicaReductionMesh.MeshData meshData = parent.meshData

		meshData.SetParent(parent) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData2 = parent.meshData
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList = meshData2.shareVertexList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		ulong local11 = 0

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.
		      = boolean.

		    if (constant26 > local11)

		        MagicaReductionMesh.MeshData meshData3 = base.MeshData
		        System.Collections.Generic.List`1<UnityEngine.Transform> boneList = meshData3.boneList
		          = boolean.

		        System.Boolean boolean2 = hashSet.Add()
		    endif
            
		    local3 += 1
		endwhile
        
		goto INSN_181A7F0F3
        
		endif
    
		local3 += 1
		ulong local19 = 0
		ulong local20 = 0

		.Dispose()

		if (local3 != 0)
        goto INSN_181A7F0F9
    endif

		if (local3 == 0)
        goto INSN_181A7EEEC
    endif
		System.Int32 -1 = 4294967295

		INSN_181A7EEEC:
		System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		list..ctor(hashSet) //(IEnumerable`1 collection)
		MagicaReductionMesh.MeshData meshData4 = parent.meshData

		meshData4.SetParent(parent) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData5 = parent.meshData
		System.Collections.Generic.List`1<MagicaReductionMesh.MeshData/ShareVertex> shareVertexList2 = meshData5.shareVertexList

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
        goto INSN_181A7F04A
    endif
		  = local2.
		  = boolean3.

		if (constant58 > local20)

		MagicaReductionMesh.MeshData meshData6 = .MeshData
		System.Collections.Generic.List`1<UnityEngine.Transform> boneList2 = meshData6.boneList
		  = boolean3.

		System.Int32 int32 = list.IndexOf()
		boolean3. = int32
		endif
    
		local19 += 1
		endwhile

		goto INSN_181A7F122


		INSN_181A7F04A:

		.Dispose()

		if (local3 != 0)
    goto INSN_181A7F128
endif

		MagicaReductionMesh.MeshData meshData7 = .MeshData
		meshData7.boneList = list
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181A7F0F3:
		throw new System.NullReferenceException()

		INSN_181A7F0F9:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181A7F122:
		throw new System.NullReferenceException()

		INSN_181A7F128:



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionData
	System.Void .ctor()

		base..ctor()
		return


