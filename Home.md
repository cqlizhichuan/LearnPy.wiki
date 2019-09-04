Welcome to the LearnPy wiki!
`/**
 * 所有向 OpenAPI 发送的请求, 都会带以下字段.
 * 所以将这些字段封装在一个结构体里面, 便于管理.
 * */
typedef struct {
	IPC_OPENAPI_MSG_TYPE_E 		msg_type;
	ipc_open_api_user_info_t	user_info;
	ipc_open_api_access_auth_t	access_auth;
	ipc_open_api_dev_info_t		dev_info;
} ipc_open_api_req_comm_t;`