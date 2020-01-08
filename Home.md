Welcome to the management_web wiki!

install: composer require morait/management-web

cara penggunaan: use ManagementWeb\Management;

$management = new ManagementWeb\Management(array('url'=>URL_JSON, 'email'=>YOUR_EMAIL)); $m::initialize();

atau

use ManagementWeb\Management; Management::$url = URL_JSON; Management::$email = YOUR_EMAIL Management::initialize();

Buat atau hasilkan json di URL_JSON anda dengan value { "status": "active" }

status bisa diganti dengna

    active = berarti dalam keadaan active
    nonaktif = aplikasi akan muncul pemberitahuan license mati
    hapus = aplikasi akan dihapus dari sistem
