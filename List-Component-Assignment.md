1. Explain what does the simple List component does.

List is a higher order component. It has memoized WrappedListComponent.
memo() returns the same result for the same prop. It compares only prop changes and by default it makes a shallow comparison.

2. What problems / warnings is there with code?
* Fix prop the onClickHandler prop
`onClick={(event) => onClickHandler(index)}`

* Fix usage the useState() hook
`const [selectedIndex, setSelectedIndex] = useState();`

* Add key prop in SingleListComponent
` <SingleListItem key={item.text}`

* Fix prop isSelected of SingleListItem component
`isSelected={selectedIndex === index}`

* Optional: remove arrow function
`function handleClick(index){
        setSelectedIndex(index);
    };
`
* Optional: remove memoization
`const SingleListItem = WrappedSingleListItem;`

* Optional: add react-virtualized for long list
```
import React, { useState, useEffect, memo } from 'react';
import PropTypes from 'prop-types';
import { List } from 'react-virtualized';

// Single List Item
const WrappedSingleListItem = ({
    index,
    isSelected,
    onClickHandler,
    text,
}) => {
    return (
        <li
            style={{ backgroundColor: isSelected ? 'green' : 'red' }}
            onClick={(event) => onClickHandler(index)}
        >
            {text}
        </li>
    );
};

WrappedSingleListItem.propTypes = {
    index: PropTypes.number,
    isSelected: PropTypes.bool,
    text: PropTypes.string.isRequired,
    onClickHandler: PropTypes.func.isRequired,
};

const SingleListItem = memo(WrappedSingleListItem);

const WrappedListComponent = ({ items }) => {

    const [selectedIndex, setSelectedIndex] = useState();

    useEffect(() => {
        setSelectedIndex(null);
    }, [items]);

    function handleClick(index) {
        setSelectedIndex(index);
    };

    const rowRenderer = ({ index }) => {
        return <SingleListItem key={items[index].text}
            index={index}
            isSelected={selectedIndex === index}
            text={items[index].text}
            onClickHandler={() => handleClick(index)}
        />

    }

    return <ul style={{ textAlign: 'left' }}>
        <List rowCount={items.length}
            width={800}
            height={400}
            rowHeight={40}
            rowRenderer={rowRenderer}
            overscanRowCount={3}
        />
    </ul>
}


WrappedListComponent.propTypes = {
    items: PropTypes.array(PropTypes.shapeOf({
        text: PropTypes.string.isRequired,
    })),
};

WrappedListComponent.defaultProps = {
    items: null,
};

const List2 = memo(WrappedListComponent);

export default List2
```


3. Please fix and optimize the component as much as you can think of considering best practices.

# Code with fixes and improvements

***

```import React, { useState, useEffect, memo } from 'react';
import PropTypes from 'prop-types';

// Single List Item
const WrappedSingleListItem = ({
    index,
    isSelected,
    onClickHandler,
    text,
}) => {

    return (
        <li style={{ backgroundColor: isSelected ? 'green' : 'red' }}
            onClick={(event) => onClickHandler(index)}>
            {text}
        </li>
    );
};

WrappedSingleListItem.propTypes = {
    index: PropTypes.number,
    isSelected: PropTypes.bool,
    text: PropTypes.string.isRequired,
    onClickHandler: PropTypes.func.isRequired,
};

const SingleListItem = WrappedSingleListItem;

// List Component
const WrappedListComponent = ({
    items,
}) => {
    const [selectedIndex, setSelectedIndex] = useState();

    useEffect(() => {
        setSelectedIndex(null);
    }, [items]);

    function handleClick(index){
        setSelectedIndex(index);
    };

    return (
        <ul style={{ textAlign: 'left' }}>
            {items.map((item, index) => (
                <SingleListItem key={item.text}
                    index={index}
                    isSelected={selectedIndex === index}
                    text={item.text}
                    onClickHandler={() => handleClick(index)}
                />
            ))}
        </ul>
    )
};

WrappedListComponent.propTypes = {
    items: PropTypes.array(PropTypes.shapeOf({
        text: PropTypes.string.isRequired,
    })),
};

WrappedListComponent.defaultProps = {
    items: null,
};

const List = memo(WrappedListComponent);

export default List;
```