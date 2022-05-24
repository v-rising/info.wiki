Type: ReductionMesh


	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMesh
	MagicaReductionMesh.ReductionMesh/ReductionWeightMode get_WeightMode()
		MagicaReductionMesh.ReductionMesh/ReductionWeightMode WeightMode = this.<WeightMode>k__BackingField
		return WeightMode



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMesh
	System.Void set_WeightMode(MagicaReductionMesh.ReductionMesh/ReductionWeightMode value)
		this.<WeightMode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMesh
	MagicaReductionMesh.MeshData get_MeshData()
		MagicaReductionMesh.MeshData meshData = this.meshData

		meshData.SetParent(this) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData2 = this.meshData
		return meshData2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMesh
	MagicaReductionMesh.ReductionData get_ReductionData()
		MagicaReductionMesh.ReductionData reductionData = this.reductionData

		reductionData.SetParent(this) //(ReductionMesh parent)
		MagicaReductionMesh.ReductionData reductionData2 = this.reductionData
		return reductionData2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMesh
	MagicaReductionMesh.DebugData get_DebugData()
		MagicaReductionMesh.DebugData debugData = this.debugData

		debugData.SetParent(this) //(ReductionMesh parent)
		MagicaReductionMesh.DebugData debugData2 = this.debugData
		return debugData2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMesh
	System.Int32 AddMesh(System.Boolean isSkinning, UnityEngine.Mesh mesh, System.Collections.Generic.List`1<UnityEngine.Transform> bones, UnityEngine.Matrix4x4[] bindPoseList, UnityEngine.BoneWeight[] boneWeightList)
		MagicaReductionMesh.MeshData meshData = this.meshData

		meshData.SetParent(this) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData2 = this.meshData

		System.Int32 int32 = meshData2.AddMesh()
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMesh
	System.Int32 AddMesh(UnityEngine.Renderer ren)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(ren, local3) //(Object x, Object y)

		if (boolean == False)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( == SkinnedMeshRenderer)
		    else
		        ulong local5 = 0
		    endif
            
		    ulong local6 = 0

		    if (ren != 0)
                goto INSN_1836106C5
            endif

		    UnityEngine.MeshFilter component = ren.GetComponent<UnityEngine.MeshFilter>()
		    System.Collections.Generic.List`1<UnityEngine.Transform> list = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		    list..ctor()

		    UnityEngine.Transform transform = ren.transform

		    list.Add(transform) //(T item)
		    MagicaReductionMesh.MeshData meshData = this.meshData

		    meshData.SetParent(this) //(ReductionMesh parent)
		    MagicaReductionMesh.MeshData meshData2 = this.meshData

		    UnityEngine.Mesh sharedMesh = component.sharedMesh

		    System.Int32 int32 = meshData2.AddMesh()
		    return int32

		    INSN_1836106C5:
		      = list.

		    if ( != sharedMesh)
                goto INSN_1836106DC
            endif

		    INSN_1836106DC:
		    ulong local17 = 0
		    MagicaReductionMesh.MeshData meshData3 = this.meshData

		    meshData3.SetParent(this) //(ReductionMesh parent)
		    MagicaReductionMesh.MeshData meshData4 = this.meshData

		    UnityEngine.Mesh sharedMesh2 = meshData2.sharedMesh

		    UnityEngine.Transform[] bones = meshData2.bones
		    System.Collections.Generic.List`1<UnityEngine.Transform> list2 = new System.Collections.Generic.List`1<UnityEngine.Transform>()

		    list2..ctor(bones) //(IEnumerable`1 collection)

		    UnityEngine.Mesh sharedMesh3 = meshData2.sharedMesh

		    UnityEngine.Matrix4x4[] bindposes = sharedMesh3.bindposes

		    UnityEngine.Mesh sharedMesh4 = meshData2.sharedMesh

		    UnityEngine.BoneWeight[] boneWeightsImpl = sharedMesh4.GetBoneWeightsImpl()
		endif
        

		UnityEngine.Debug.LogError("Renderer is NUll!") //(Object message)
		return -1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMesh
	System.Int32 AddMesh(UnityEngine.Transform root, System.Collections.Generic.List`1<UnityEngine.Vector3> posList, System.Collections.Generic.List`1<UnityEngine.Vector3> norList, System.Collections.Generic.List`1<UnityEngine.Vector4> tanList, System.Collections.Generic.List`1<UnityEngine.Vector2> uvList, System.Collections.Generic.List`1<System.Int32> triangleList)
		MagicaReductionMesh.MeshData meshData = this.meshData

		meshData.SetParent(this) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData2 = this.meshData

		System.Int32 int32 = meshData2.AddMesh()
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMesh
	System.Void Reduction(System.Single zeroRadius, System.Single radius, System.Single polygonLength, System.Boolean createTetra)
		ulong local5 = 0

		if (zeroRadius > local5)
		    MagicaReductionMesh.ReductionData reductionData = this.reductionData

		    reductionData.SetParent(this) //(ReductionMesh parent)
		    MagicaReductionMesh.ReductionData reductionData2 = this.reductionData
		    MagicaReductionMesh.NearPointReduction nearPointReduction = new MagicaReductionMesh.NearPointReduction()

		    nearPointReduction..ctor(zeroRadius) //(Single radius)
		    MagicaReductionMesh.ReductionMesh parent = reductionData2.parent
		    MagicaReductionMesh.MeshData meshData = parent.meshData

		    meshData.SetParent(parent) //(ReductionMesh parent)
		    MagicaReductionMesh.MeshData meshData2 = parent.meshData

		    nearPointReduction.Create(meshData2) //(MeshData meshData)

		    nearPointReduction.Reduction()
		endif
        

		if (radius <= local5)
            goto INSN_183610A77
        endif
		MagicaReductionMesh.ReductionData reductionData3 = this.reductionData

		reductionData3.SetParent(this) //(ReductionMesh parent)
		MagicaReductionMesh.ReductionData reductionData4 = this.reductionData
		MagicaReductionMesh.NearPointReduction nearPointReduction2 = new MagicaReductionMesh.NearPointReduction()
		zeroRadius = radius

		nearPointReduction2..ctor(zeroRadius) //(Single radius)
		MagicaReductionMesh.ReductionMesh parent2 = reductionData4.parent
		MagicaReductionMesh.MeshData meshData3 = parent2.meshData

		meshData3.SetParent(parent2) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData4 = parent2.meshData

		nearPointReduction2.Create(meshData4) //(MeshData meshData)

		nearPointReduction2.Reduction()

		INSN_183610A77:

		if (polygonLength <= local5)
            goto INSN_183610BC9
        endif
		MagicaReductionMesh.ReductionData reductionData5 = this.reductionData

		reductionData5.SetParent(this) //(ReductionMesh parent)
		MagicaReductionMesh.ReductionData reductionData6 = this.reductionData
		MagicaReductionMesh.PolygonLinkReduction polygonLinkReduction = new MagicaReductionMesh.PolygonLinkReduction()
		System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point> list = new System.Collections.Generic.List`1<MagicaReductionMesh.PolygonLinkReduction/Point>()

		list..ctor()
		polygonLinkReduction.pointList = list
		System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point> dictionary = new System.Collections.Generic.Dictionary`2<MagicaReductionMesh.MeshData/ShareVertex,MagicaReductionMesh.PolygonLinkReduction/Point>()

		dictionary..ctor()
		polygonLinkReduction.pointDict = dictionary

		polygonLinkReduction..ctor()
		polygonLinkReduction.reductionLength = polygonLength
		MagicaReductionMesh.ReductionMesh parent3 = reductionData6.parent
		MagicaReductionMesh.MeshData meshData5 = parent3.meshData

		meshData5.SetParent(parent3) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData6 = parent3.meshData

		polygonLinkReduction.Create(meshData6) //(MeshData meshData)

		polygonLinkReduction.Reduction()

		INSN_183610BC9:
		MagicaReductionMesh.MeshData meshData7 = this.meshData

		meshData7.SetParent(this) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData8 = this.meshData

		meshData8.UpdateMeshData()
		MagicaReductionMesh.ReductionData reductionData7 = this.reductionData

		reductionData7.SetParent(this) //(ReductionMesh parent)
		MagicaReductionMesh.ReductionData reductionData8 = this.reductionData

		reductionData8.ReductionBone()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMesh
	MagicaReductionMesh.FinalData GetFinalData(UnityEngine.Transform root)
		MagicaReductionMesh.MeshData meshData = this.meshData

		meshData.SetParent(this) //(ReductionMesh parent)
		MagicaReductionMesh.MeshData meshData2 = this.meshData

		MagicaReductionMesh.FinalData finalData = meshData2.GetFinalData(root) //(Transform root)
		return finalData
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaReductionMesh.ReductionMesh
	System.Void .ctor()
		MagicaReductionMesh.MeshData meshData = new MagicaReductionMesh.MeshData()

		meshData..ctor()
		this.meshData = meshData
		MagicaReductionMesh.ReductionData reductionData = new MagicaReductionMesh.ReductionData()

		reductionData..ctor()
		this.reductionData = reductionData
		MagicaReductionMesh.DebugData debugData = new MagicaReductionMesh.DebugData()

		debugData..ctor()
		this.debugData = debugData

		base..ctor()
		return


