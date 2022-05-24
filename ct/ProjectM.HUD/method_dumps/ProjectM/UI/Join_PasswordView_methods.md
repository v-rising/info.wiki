Type: Join_PasswordView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Join_PasswordView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Join_PasswordView
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Join_PasswordView
	System.Void Awake()
		TMPro.TMP_InputField passwordInput = this.PasswordInput
		TMPro.TMP_InputField/SubmitEvent m_OnSubmit = passwordInput.m_OnSubmit
		UnityEngine.Events.UnityAction`1<System.String> unityAction = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction..ctor(this, {'<Awake>b__6_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnSubmit.AddListener(unityAction) //(UnityAction`1 call)
		ProjectM.UI.SimpleStunButton connectButton = this.ConnectButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = connectButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'Connect' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction2) //(UnityAction call)
		ProjectM.UI.SimpleStunButton cancelButton = this.CancelButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = cancelButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'Cancel' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction3) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Join_PasswordView
	System.Void Cancel()
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Join_PasswordView
	System.Void Connect()

		if ( != 0)

		    T value = .Value
		    TMPro.TMP_InputField passwordInput = this.PasswordInput

		    Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		    ulong local6 = 0
		      = fixedString128.
		    System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		    System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		    System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		    System.Byte byte00144 = fixedString128.bytes.offset0064.byte0014
		    System.Byte byte00145 = fixedString128.bytes.offset0080.byte0014
		    System.Byte byte00146 = fixedString128.bytes.offset0096.byte0014

		    Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		    ProjectM.ClientWorldManager existingSystem = defaultWorld.GetExistingSystem<ProjectM.ClientWorldManager>()

		    existingSystem.DestroyClientWorlds()

		    ProjectM.UI.GameHelper.LaunchGame()

		    ProjectM.GameBootstrap gameBootstrap = UnityEngine.Object.FindObjectOfType<ProjectM.GameBootstrap>()
		    ulong local20 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(gameBootstrap, local20) //(Object x, Object y)

		    if (boolean != False)
		        System.Int32 1 = 1

		        existingSystem.BeginCreateClientWorlds(1, True) //(Int32 numClientWorlds, Boolean canAutoConnect)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Join_PasswordView
	System.Void Update()
		ulong local2 = 0
		ulong local3 = 0

		if ( == local2)
		    ulong local4 = 0

		    Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		    Unity.Entities.EntityManager entityManager = defaultWorld.EntityManager
		    System.Int32 1 = 1
		    Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[0]

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PasswordGameConnect' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		    local8[0] = componentType

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)

		        Unity.Collections.NativeArray`1<ProjectM.PasswordGameConnect> nativeArray = .ToComponentDataArray<ProjectM.PasswordGameConnect>()

		        ..ctor()

		        Unity.Entities.EntityManager entityManager2 = defaultWorld.EntityManager
		        System.Int32 2 = 2

		        Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()

		        .DestroyEntity()
		    endif
            

		    .Dispose()

		    if (constant48 != 0)
                goto INSN_18240041C
            endif
		endif
        
		return
		throw new System.IndexOutOfRangeException()

		INSN_18240041C:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Join_PasswordView
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Join_PasswordView
	System.Void <Awake>b__6_0(System.String x)

		if ( != 0)

		    T value = .Value
		    TMPro.TMP_InputField passwordInput = this.PasswordInput

		    Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString128.op_Implicit()
		    ulong local7 = 0
		      = fixedString128.
		    System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		    System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		    System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		    System.Byte byte00144 = fixedString128.bytes.offset0064.byte0014
		    System.Byte byte00145 = fixedString128.bytes.offset0080.byte0014
		    System.Byte byte00146 = fixedString128.bytes.offset0096.byte0014

		    Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		    ProjectM.ClientWorldManager existingSystem = defaultWorld.GetExistingSystem<ProjectM.ClientWorldManager>()

		    existingSystem.DestroyClientWorlds()

		    ProjectM.UI.GameHelper.LaunchGame()

		    ProjectM.GameBootstrap gameBootstrap = UnityEngine.Object.FindObjectOfType<ProjectM.GameBootstrap>()
		    ulong local21 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(gameBootstrap, local21) //(Object x, Object y)

		    if (boolean != False)
		        System.Int32 1 = 1

		        existingSystem.BeginCreateClientWorlds(1, True) //(Int32 numClientWorlds, Boolean canAutoConnect)
		    endif
            
		    return
		    throw new System.NullReferenceException()


