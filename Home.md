```php
yii::import ( 'ext.Http' );
		$ihttp = new Http ();
		$content = $ihttp->http_post ( $url, $dat );
		return $this->result ( $content );


if (is_array ( $content )) {
			$result = json_decode ( $content ['content'], true );
			if (empty ( $result ['errcode'] )) {
				return $result;
			} else {
			    if ($result ['errcode'] == '40001') {
			        //access_token验证失败，重新验证，会一直复制去拿，所以请确保接口访问的准确性
			        Yii::app()->cache[$this->account['AppId']]=null;
			        $this->account ['access_token']='';
			        $this->account ['expire']='';
			        return 'refresh_access_token';


			    }
				if ($this->debug) {
					$this->error = "微信公众平台返回接口错误. \n错误代码为: {$result['errcode']} \n错误信息为: {$result['errmsg']} \n错误描述为: " . $this->error_code ( $result ['errcode'] );
				}

				return false;
			}
		} else {
			if ($this->debug) {
				$this->error = $content;
			}
			return false;
		}
```