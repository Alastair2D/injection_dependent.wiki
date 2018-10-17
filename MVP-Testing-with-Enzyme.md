## MVP Testing

Enzyme Docs: https://airbnb.io/enzyme/

[Shallow Rendering API](https://airbnb.io/enzyme/docs/api/shallow.html) used to test components as a unit, ensuring tests aren't indirectly asserting behaviour on child components. 

import React from 'react';
import {shallow} from 'enzyme';
import PreviousSite from '../src/PreviousSite';

describe("App", () => {
    let app
    beforeEach(() => {
      app = shallow(<App />)     ...

 ... then we nest describe blocks for individual components