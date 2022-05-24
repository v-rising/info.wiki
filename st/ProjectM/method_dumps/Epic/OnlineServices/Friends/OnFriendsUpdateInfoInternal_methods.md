Type: OnFriendsUpdateInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfoInternal
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfoInternal
	Epic.OnlineServices.EpicAccountId get_TargetUserId()
		System.IntPtr m_TargetUserId = this.m_TargetUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfoInternal
	Epic.OnlineServices.Friends.FriendsStatus get_PreviousStatus()
		Epic.OnlineServices.Friends.FriendsStatus m_PreviousStatus = this.m_PreviousStatus
		return m_PreviousStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfoInternal
	Epic.OnlineServices.Friends.FriendsStatus get_CurrentStatus()
		Epic.OnlineServices.Friends.FriendsStatus m_CurrentStatus = this.m_CurrentStatus
		return m_CurrentStatus


