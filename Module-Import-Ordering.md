When importing, your import order should adhere to the standards laid out below:

```js
// third-party libraries
import dotenv from 'dotenv';
import * as moment from 'moment';

// helper functions
import { capitalize } from '../../helpers/capitalize';

// every other files not named here, can be imported here
import otherFile from '../../otherFolder/otherFile';

// Repository classes
import DemoRepository from '../repositories/DemoRepository';

// Controllers
import DemoController from '../controllers/DemoController';

```

In summary, all third-party modules should be imported first, followed by utility or helper modules, other files which are not named here if any, then repository classes and finally controller class respectively.