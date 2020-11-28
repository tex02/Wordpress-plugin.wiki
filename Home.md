
add_action('admin_menu', 'source_playground_dollar_menu_setting');

function source_playground_dollar_menu_setting()
{
    global $_wp_last_object_menu;
    add_menu_page(__('달러환율산출(소스놀이터)', 'source-playground-dollar'), '달러환율산출','manage_options','source_playground_dollar_index','source_playground_dollar_index','dashicons-clock', $wp_last_object_menu);
}

function source_playground_dollar_index()
{
    include "dollar_rate.php";
}

/* 활성화 시에 작동하게 됩니다 */ 
register_activation_hook(__FILE__, 'source_playground_dollar_activation');
function source_playground_dollar_activation(){


    //설치 작업을 넣습니다
    //예를 들어서 mysql table을 생성합니다.
}

/* 활성화 시에 작동하게 됩니다 */ 
register_deactivation_hook(__FILE__, 'source_playground_dollar_deactivation');
function source_playground_dollar_deactivation(){
    //캐시를 없애주거나 옵션 정보들을 삭제하게 됩니다

    //설치 작업을 넣습니다
    //예를 들어서 mysql table을 생성합니다.
}

/* 삭제시에 작동하게 됩니다 */ 
register_uninstall_hook(__FILE__, 'source_playground_dollar_uninstall');
function source_playground_dollar_uninstall(){

    //캐시를 없애주거나 옵션 정보들을 삭제하게 됩니다

    //설치 작업을 넣습니다
    //예를 들어서 mysql table을 생성합니다.
}


?>