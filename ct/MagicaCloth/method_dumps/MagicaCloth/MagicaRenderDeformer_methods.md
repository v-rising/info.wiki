Type: MagicaRenderDeformer


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	MagicaCloth.PhysicsTeam/TeamCullingMode get_cullModeCash()
		MagicaCloth.PhysicsTeam/TeamCullingMode cullModeCash = this.<cullModeCash>k__BackingField
		return cullModeCash



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void set_cullModeCash(MagicaCloth.PhysicsTeam/TeamCullingMode value)
		this.<cullModeCash>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	MagicaCloth.ComponentType GetComponentType()
		return 0xBB8



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Int32 GetDataHash()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	MagicaCloth.RenderMeshDeformer get_Deformer()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer
		return deformer2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void Reset()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void OnValidate()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		deformer2.OnValidate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void OnInit()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void OnDispose()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void OnUpdate()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void OnActive()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void OnInactive()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void OnBecameVisible()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    base.OnUpdate()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void OnBecameInvisible()

		System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		if (isInstance != False)

		    base.OnUpdate()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void UpdateCullingMode(MagicaCloth.CoreComponent caller)
		ulong local3 = 0
		ulong local4 = 0
		this.<cullModeCash>k__BackingField = local4
		MagicaCloth.RuntimeStatus status = this.status
		System.Collections.Generic.HashSet`1<MagicaCloth.RuntimeStatus> parentStatusSet = status.<parentStatusSet>k__BackingField

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (local3 != 0)
		          = local3.

		        System.Object object = .Invoke()

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		        if (boolean2 != False)
		              = object.

		            if (boolean2 > this.<cullModeCash>k__BackingField)
		                this.<cullModeCash>k__BackingField = boolean2
		            endif
                    
		            local4 += 1
		            ulong local15 = 0

		            .Dispose()

		            if (constant32 != 0)
                        goto INSN_183D3DD01
                    endif

		            if (local4 == 0)
                        goto INSN_183D3DB32
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_183D3DB32:

		            if (Dispose == 100)
                        goto INSN_183D3DB70
                    endif
		             += 48

		            System.Boolean isRendererVisible = .IsRendererVisible
		            MagicaCloth.PhysicsTeam/TeamCullingMode cullModeCash = this.<cullModeCash>k__BackingField

		            INSN_183D3DB70:
		              = isRendererVisible.
		              = isRendererVisible.

		            System.Collections.Generic.HashSet`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean3 = .MoveNext()

		            if (boolean3 == False)
                        goto INSN_183D3DCB7
                    endif

		            if (local3 == 0)
                        goto INSN_183D3DC1E
                    endif
		              = local3.

		            System.Object object2 = .Invoke()

		            INSN_183D3DC1E:

		            System.Boolean boolean4 = UnityEngine.Object.op_Implicit(local15) //(Object exists)

		            if (boolean4 == False)
                        goto INSN_183D3DBE0
                    endif

		            System.Boolean boolean5 = UnityEngine.Object.op_Inequality()

		            if (boolean5 == False)
                        goto INSN_183D3DBE0
                    endif

		            [instruction error - managed method being called is null]

		            INSN_183D3DCB7:

		            .Dispose()

		            if (constant70 != 0)
                        goto INSN_183D3DD23
                    endif
		            return
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_183D3DD01:

		            INSN_183D3DD23:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void OnChangeCalculation()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		System.Boolean isCalculate = base.IsCalculate

		deformer2.ChangeCalculation(isCalculate) //(Boolean sw)

		System.Boolean isCalculate2 = base.IsCalculate

		if (isCalculate2 != False)

		    MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		    if (instance.useDelay != False)

		        if (this.<cullModeCash>k__BackingField == 0)
		            MagicaCloth.RenderMeshDeformer deformer3 = this.deformer
		            deformer3.parent = this
		            MagicaCloth.RenderMeshDeformer deformer4 = this.deformer
		            deformer4.<IsWriteSkip>k__BackingField = True
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Int32 GetVersion()
		return 2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Int32 GetErrorVersion()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void CreateVerifyData()

		base.CreateVerifyData()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer
		System.Int32 dataHash = deformer2.dataHash
		this.deformerHash = dataHash
		deformer2.parent = this
		MagicaCloth.RenderMeshDeformer deformer3 = this.deformer
		System.Int32 dataVersion = deformer3.dataVersion
		this.deformerVersion = dataVersion
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	MagicaCloth.Define/Error VerifyData()

		MagicaCloth.Define/Error error = base.VerifyData()

		if (error == 0)
		    MagicaCloth.RenderMeshDeformer deformer = this.deformer
		    deformer.parent = this
		    MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		    if (deformer2 == 0)
                goto INSN_183D3DE37
            endif
		    deformer2.parent = this
		    MagicaCloth.RenderMeshDeformer deformer3 = this.deformer

		    MagicaCloth.Define/Error error2 = deformer3.VerifyData()

		    if (error2 == 0)
		        MagicaCloth.RenderMeshDeformer deformer4 = this.deformer
		        System.Int32 deformerHash = this.deformerHash
		        deformer4.parent = this
		        MagicaCloth.RenderMeshDeformer deformer5 = this.deformer

		        if (deformerHash != )
                    goto INSN_183D3DE27
                endif
		        System.Int32 deformerVersion = this.deformerVersion
		        deformer5.parent = this
		        MagicaCloth.RenderMeshDeformer deformer6 = this.deformer
		    endif
            
		endif
        
		return error

		INSN_183D3DE27:
		System.Int64 local14 = 701
		return local14

		INSN_183D3DE37:
		System.Int64 local15 = 700
		return local15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.String GetInformation()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		if (deformer2 == 0)

		    System.String information = base.GetInformation()
		    return information
		endif
        
		deformer2.parent = this
		MagicaCloth.RenderMeshDeformer deformer3 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer3.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void ReplaceBone(System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)

		this.Reset()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		deformer2.ReplaceBone(boneReplaceDict) //(Dictionary`2 boneReplaceDict)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void ChangeUseUnityPhysics(System.Boolean sw)
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Int32 GetEditorPositionNormalTangent(System.Collections.Generic.List`1<UnityEngine.Vector3>& wposList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wnorList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wtanList)
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		System.Int32 editorPositionNormalTangent = deformer2.GetEditorPositionNormalTangent(wposList, wnorList, wtanList) //(List`1& wposList, List`1& wnorList, List`1& wtanList)
		return editorPositionNormalTangent
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Collections.Generic.List`1<System.Int32> GetEditorTriangleList()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Collections.Generic.List`1<System.Int32> GetEditorLineList()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer2.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Collections.Generic.List`1<System.Int32> GetUseList()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> GetAllShareDataObject()

		System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> allShareDataObject = base.GetAllShareDataObject()
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		MagicaCloth.MeshData meshData = deformer2.MeshData

		allShareDataObject.Add(meshData) //(T item)
		return allShareDataObject
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	MagicaCloth.ShareDataObject DuplicateShareDataObject(MagicaCloth.ShareDataObject source)
		MagicaCloth.RenderMeshDeformer deformer = this.deformer
		deformer.parent = this
		MagicaCloth.RenderMeshDeformer deformer2 = this.deformer

		MagicaCloth.MeshData meshData = deformer2.MeshData

		System.Boolean boolean = UnityEngine.Object.op_Equality(meshData, source) //(Object x, Object y)

		if (boolean == False)
		    ulong local7 = 0
		    return local7
		endif
        
		MagicaCloth.RenderMeshDeformer deformer3 = this.deformer
		deformer3.parent = this
		MagicaCloth.RenderMeshDeformer deformer4 = this.deformer
		deformer4.parent = this
		MagicaCloth.RenderMeshDeformer deformer5 = this.deformer

		MagicaCloth.MeshData meshData2 = deformer5.MeshData

		MagicaCloth.MeshData meshData3 = MagicaCloth.ShareDataObject.Clone<MagicaCloth.MeshData>(meshData2) //(T source)

		deformer4.MeshData = meshData3
		MagicaCloth.RenderMeshDeformer deformer6 = this.deformer
		deformer6.parent = this
		MagicaCloth.RenderMeshDeformer deformer7 = this.deformer

		RootMotion.FinalIK.IKSolver/Point[] points = deformer7.GetPoints()
		return points
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaRenderDeformer
	System.Void .ctor()
		MagicaCloth.RenderMeshDeformer renderMeshDeformer = new MagicaCloth.RenderMeshDeformer()

		renderMeshDeformer..ctor()
		this.deformer = renderMeshDeformer
		this.<cullModeCash>k__BackingField = 4294967295

		base..ctor()
		return


