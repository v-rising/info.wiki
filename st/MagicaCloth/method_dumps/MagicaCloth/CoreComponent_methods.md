Type: CoreComponent


	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void ReplaceComponentBone(System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)

		this.ChangeAvatar(boneReplaceDict) //(Dictionary`2 boneReplaceDict)
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	MagicaCloth.RuntimeStatus get_Status()
		MagicaCloth.RuntimeStatus status = this.status
		return status



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Boolean get_IsVisible()
		System.Boolean IsVisible = this.<IsVisible>k__BackingField
		return IsVisible



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void set_IsVisible(System.Boolean value)
		this.<IsVisible>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Boolean get_IsCalculate()
		System.Boolean local1 = this.calculateValue == 1
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Int32 get_SaveDataHash()
		System.Int32 dataHash = this.dataHash
		return dataHash



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Int32 get_SaveDataVersion()
		System.Int32 dataVersion = this.dataVersion
		return dataVersion



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void Start()

		this.Init()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void OnEnable()
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean boolean = status.SetEnable(True) //(Boolean sw)
		MagicaCloth.RuntimeStatus status2 = this.status

		System.Boolean boolean2 = status2.UpdateStatus()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void OnDisable()
		MagicaCloth.RuntimeStatus status = this.status
		ulong local3 = 0

		System.Boolean boolean = status.SetEnable(local3) //(Boolean sw)
		MagicaCloth.RuntimeStatus status2 = this.status

		System.Boolean boolean2 = status2.UpdateStatus()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void OnDestroy()
		MagicaCloth.RuntimeStatus status = this.status

		if (status.dispose == False)

		    status.SetDispose()

		    this.OnDispose()

		    System.Boolean isInstance = MagicaCloth.CreateSingleton`1.IsInstance()

		    if (isInstance != False)

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerComponent component = instance.Component

		        component.RemoveComponent(this) //(CoreComponent comp)
		        return
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void Init()
		MagicaCloth.RuntimeStatus status = this.status
		System.Action action = new System.Action()

		action..ctor(this, MagicaCloth.CoreComponent.OnUpdateStatus) //(Object object, IntPtr method)
		status.UpdateStatusAction = action
		MagicaCloth.RuntimeStatus status2 = this.status
		System.Action action2 = new System.Action()

		action2..ctor(this, MagicaCloth.CoreComponent.OnDisconnectedStatus) //(Object object, IntPtr method)
		status2.DisconnectedAction = action2
		MagicaCloth.RuntimeStatus status3 = this.status
		System.Func`1<System.Object> func = new System.Func`1<System.Object>()

		func..ctor(this, {'<Init>b__24_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		status3.OwnerFunc = func
		MagicaCloth.RuntimeStatus status4 = this.status

		if (status4.init == False)

		    if (status4.initStart == False)

		        status4.SetInitStart()

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance

		        MagicaCloth.PhysicsManagerComponent component = instance.Component

		        component.AddComponent(this) //(CoreComponent comp)

		        MagicaCloth.Define/Error error = this.VerifyData()

		        if (error != 0)
                    goto INSN_181FA15C6
                endif

		        this.OnInit()
		        MagicaCloth.RuntimeStatus status5 = this.status

		        System.Boolean isInitError = status5.IsInitError

		        if (isInitError == False)
		            MagicaCloth.RuntimeStatus status6 = this.status

		            status6.SetInitComplete()
		            MagicaCloth.RuntimeStatus status7 = this.status

		            System.Boolean boolean = status7.UpdateStatus()
		        endif
                
		        return

		        INSN_181FA15C6:

		        status4.SetInitError()
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void OnUpdateStatus()
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean isActive = status.IsActive

		if (isActive == False)

		    if (this.nowUseUnityPhysics != isActive)
		        this.nowUseUnityPhysics = isActive
		        ulong local4 = 0

		        this.ChangeUseUnityPhysics(local4) //(Boolean sw)
		    endif
            
		    this.calculateValue = 0

		    System.Int32 dataHash = this.GetDataHash()
		    return
		endif
        

		this.OnActive()

		if (this.nowUseUnityPhysics != False)
            goto INSN_181FA1766
        endif

		if (this.useUnityPhysicsCount <= 0)
            goto INSN_181FA1766
        endif
		this.nowUseUnityPhysics = True

		this.ChangeUseUnityPhysics(True) //(Boolean sw)

		INSN_181FA1766:

		System.Int32 dataHash2 = this.GetDataHash()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void OnDisconnectedStatus()

		System.Int32 dataHash = this.GetDataHash()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void SetUseUnityPhysics(System.Boolean sw)
		this.useUnityPhysicsCount = sw

		UnityEngine.Debug.Assert(sw) //(Boolean condition)
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean isActive = status.IsActive

		if (isActive != False)
		    System.Boolean local6 = this.useUnityPhysicsCount > 0

		    if (local6 != this.nowUseUnityPhysics)
		        this.nowUseUnityPhysics = local6

		        this.ChangeUseUnityPhysics(local6) //(Boolean sw)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void ActiveUseUnityPhysics()

		if (this.nowUseUnityPhysics == False)

		    if (this.useUnityPhysicsCount > 0)
		        this.nowUseUnityPhysics = True

		        System.Int32 dataHash = this.GetDataHash()
		        return
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void InactiveUseUnityPhysics()

		if (this.nowUseUnityPhysics != False)
		    this.nowUseUnityPhysics = False

		    System.Int32 dataHash = this.GetDataHash()
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void ChangeUseUnityPhysics(System.Boolean sw)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Boolean IsUseUnityPhysics()
		System.Boolean local1 = this.useUnityPhysicsCount > 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> GetAllShareDataObject()
		System.Collections.Generic.List`1<MagicaCloth.ShareDataObject> list = new System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>()

		list..ctor()
		return list



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void SetUserEnable(System.Boolean sw)
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean boolean = status.SetUserEnable(sw) //(Boolean sw)

		if (boolean != False)
		    MagicaCloth.RuntimeStatus status2 = this.status

		    System.Boolean boolean2 = status2.UpdateStatus()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void UpdateCullingMode(MagicaCloth.CoreComponent Caller)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void OnChangeCalculation()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	MagicaCloth.Define/Error VerifyData()
		System.Int32 dataVersion = this.dataVersion

		if (dataVersion != 0)

		    if (this.dataHash != 0)

		        if (dataVersion > 0)

		            System.Int32 errorVersion = this.GetErrorVersion()

		            if (errorVersion > 0)
		                System.Int32 dataVersion2 = this.dataVersion

		                System.Int32 errorVersion2 = this.GetErrorVersion()
		                return 102
		            endif
                    
		            ulong local5 = 0
		            return local5
		        endif
                
		        return 101
		    endif
            
		    return 100



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	MagicaCloth.Define/Error VerityDataVersion()
		System.Int32 dataVersion = this.dataVersion

		if (dataVersion != 0)

		    System.Int32 version = this.GetVersion()
		    ulong local3 = 0
		    return local3
		endif
        
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void CreateVerifyData()

		System.Int32 dataHash = this.GetDataHash()
		this.dataHash = dataHash

		System.Int32 version = this.GetVersion()
		this.dataVersion = version
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.String GetInformation()
		return "No information."



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void ChangeAvatar(System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)
		MagicaCloth.RuntimeStatus status = this.status

		System.Boolean isActive = status.IsActive

		if (isActive != False)
		    MagicaCloth.RuntimeStatus status2 = this.status
		    ulong local7 = 0

		    System.Boolean boolean = status2.SetEnable(local7) //(Boolean sw)
		    MagicaCloth.RuntimeStatus status3 = this.status

		    System.Boolean boolean2 = status3.UpdateStatus()
		endif
        

		this.ReplaceBone(boneReplaceDict) //(Dictionary`2 boneReplaceDict)

		if (isActive == False)
            goto INSN_181FA11ED
        endif
		MagicaCloth.RuntimeStatus status4 = this.status

		System.Boolean boolean3 = status4.SetEnable(True) //(Boolean sw)
		MagicaCloth.RuntimeStatus status5 = this.status

		System.Boolean boolean4 = status5.UpdateStatus()

		INSN_181FA11ED:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void ReplaceBone(System.Collections.Generic.Dictionary`2<UnityEngine.Transform,UnityEngine.Transform> boneReplaceDict)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Int32 GetEditorPositionNormalTangent(System.Collections.Generic.List`1<UnityEngine.Vector3>& wposList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wnorList, System.Collections.Generic.List`1<UnityEngine.Vector3>& wtanList)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Collections.Generic.List`1<System.Int32> GetEditorTriangleList()
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Collections.Generic.List`1<System.Int32> GetEditorLineList()
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Collections.Generic.List`1<System.Int32> GetSelectionList()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Collections.Generic.List`1<System.Int32> GetUseList()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Void .ctor()
		MagicaCloth.RuntimeStatus runtimeStatus = new MagicaCloth.RuntimeStatus()

		runtimeStatus..ctor()
		this.status = runtimeStatus
		this.calculateValue = 4294967295

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CoreComponent
	System.Object <Init>b__24_0()
		return this


