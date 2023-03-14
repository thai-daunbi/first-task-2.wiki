web.php <br/>
![스크린샷 2023-03-14 155733](https://user-images.githubusercontent.com/126050099/224920454-f40fd9ca-0ff5-4f4d-84c0-939f32e24a7c.png)

UserController.php
![스크린샷 2023-03-14 155827](https://user-images.githubusercontent.com/126050099/224920572-f004f59b-f5b7-4780-b4cd-4cc7260b3c10.png)

`$router->get('getUser', 'UserController@index'); //id를 넘기지 않아도 db전체를 보여줌` <br/>
`$router->post('user', 'UserController@store'); //추가`  
`$router->get('getUser/{id}', 'UserController@show'); //id를 파라미터로 넘겨서 그 아이디에 해당하는 행을 보여줌`   <br/> 
`$router->patch('getUser/{id}', 'UserController@update'); //id를 넣으면 고칠 수 있음`    <br/>
`$router->delete('getUser/{id}', 'UserController@destroy'); //id를 넣으면 넣은 id의 행을 지울 수 있음`   

![스크린샷 2023-03-14 155500](https://user-images.githubusercontent.com/126050099/224948162-6e762dff-953c-4cce-9fbb-cf24c409b5da.png)
![스크린샷 2023-03-14 175406](https://user-images.githubusercontent.com/126050099/224948193-c0fb0c20-956b-4f98-90e8-e4c40e9d4628.png)
날짜 방식 바꾸는 법
models/User.php에
`use Carbon\Carbon;`

   public function getCreatedAtAttribute($value)
    {
        return Carbon::parse($value)->format('Y/m/d H:i:s');
    }

    public function getUpdatedAtAttribute($value)
    {
        return Carbon::parse($value)->format('Y/m/d H:i:s');
    } 
추가
