Type: VOIPMenuMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VOIPMenuMapper
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'VOIPMenu' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local6[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant24

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VOIPMenuMapper
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VOIPMenuMapper
	System.Void OnStartRunning()
		. = 18446744073709551614

		if (constant1 == 0)
		endif
        
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 524) //(IInputContext inputContext, World contextOwner, Int32 order)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize(this) //(VOIPMenuMapper componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnStartRunning_LambdaJob0_entityQuery = this.<>OnStartRunning_LambdaJob0_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.VOIPMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnStartRunning_LambdaJob0_profilerMarker = this.<>OnStartRunning_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.VOIPMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(local8, <>OnStartRunning_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant14 != 0)
            goto INSN_1805D9D01
        endif
		return

		INSN_1805D9D01:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VOIPMenuMapper
	System.Void ConnectClicked()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ulong local3 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.VivoxClientEvent>(entityManager, local3) //(EntityManager entityManager, T eventData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VOIPMenuMapper
	System.Void DisconnectClicked()
		. = 1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VOIPMenuMapper
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VOIPMenuMapper
	System.Void OnUpdate()
		ProjectM.UI.VOIPMenu _Menu = this._Menu
		ProjectM.UI.SimpleStunButton disconnectButton = _Menu.DisconnectButton

		StunShared.UI.UIHelper.SetActive(disconnectButton, True) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.VOIPMenu _Menu2 = this._Menu
		ProjectM.UI.SimpleStunButton connectButton = _Menu2.ConnectButton
		ulong local7 = 0

		StunShared.UI.UIHelper.SetActive(connectButton, local7) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.VOIPMenu _Menu3 = this._Menu
		LocalizedText status = _Menu3.Status

		status.ForceSet("Connected") //(String text)
		ProjectM.UI.VOIPMenu _Menu4 = this._Menu
		ProjectM.UI.SimpleStunButton disconnectButton2 = _Menu4.DisconnectButton
		ulong local14 = 0

		StunShared.UI.UIHelper.SetActive(disconnectButton2, local14) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.VOIPMenu _Menu5 = this._Menu
		ProjectM.UI.SimpleStunButton connectButton2 = _Menu5.ConnectButton

		StunShared.UI.UIHelper.SetActive(connectButton2, True) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.VOIPMenu _Menu6 = this._Menu
		LocalizedText status2 = _Menu6.Status

		status2.ForceSet("Not Connected") //(String text)
		ProjectM.UI.VOIPMenu _Menu7 = this._Menu
		LocalizedText status3 = _Menu7.Status

		status3.ForceSet("Connecting") //(String text)
		ProjectM.UI.VOIPMenu _Menu8 = this._Menu
		ProjectM.UI.SimpleStunButton disconnectButton3 = _Menu8.DisconnectButton
		ulong local27 = 0

		StunShared.UI.UIHelper.SetActive(disconnectButton3, local27) //(MonoBehaviour behaviour, Boolean isActive)
		ProjectM.UI.VOIPMenu _Menu9 = this._Menu
		ProjectM.UI.SimpleStunButton connectButton3 = _Menu9.ConnectButton
		ulong local31 = 0

		StunShared.UI.UIHelper.SetActive(connectButton3, local31) //(MonoBehaviour behaviour, Boolean isActive)
		return
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VOIPMenuMapper
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VOIPMenuMapper
	System.Void <OnStartRunning>b__7_0(Unity.Entities.Entity entity, ProjectM.UI.VOIPMenu menu)
		ProjectM.UI.VOIPMenu _Menu = this._Menu
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_Menu, local5) //(Object x, Object y)

		if (boolean == False)
		    this._Menu = menu
		    ProjectM.UI.VOIPMenu _Menu2 = this._Menu
		    ProjectM.UI.SimpleStunButton connectButton = _Menu2.ConnectButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = connectButton.m_OnClick

		    m_OnClick.RemoveAllListeners()
		    ProjectM.UI.VOIPMenu _Menu3 = this._Menu
		    ProjectM.UI.SimpleStunButton disconnectButton = _Menu3.DisconnectButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = disconnectButton.m_OnClick

		    m_OnClick2.RemoveAllListeners()
		    ProjectM.UI.VOIPMenu _Menu4 = this._Menu
		    ProjectM.UI.SimpleStunButton connectButton2 = _Menu4.ConnectButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = connectButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'ConnectClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick3.AddListener(unityAction) //(UnityAction call)
		    ProjectM.UI.VOIPMenu _Menu5 = this._Menu
		    ProjectM.UI.SimpleStunButton disconnectButton2 = _Menu5.DisconnectButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = disconnectButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		    unityAction2..ctor(this, {'DisconnectClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick4.AddListener(unityAction2) //(UnityAction call)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VOIPMenuMapper
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.VOIPMenu>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnStartRunning_LambdaJob0_entityQuery = constant28
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.VOIPMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant34 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnStartRunning_LambdaJob0", {'constant34' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnStartRunning_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.VOIPMenuMapper
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.VOIPMenu>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


